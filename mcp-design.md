# MCP Design

## Purpose

Kassandra's MCP package provides the AI assistant with a controlled set of
project-management tools. A user asks a question in the Vaadin UI, the model
selects one or more tools when it needs system data or must change it, and the
assistant returns a streamed answer.

The package name reflects the Model Context Protocol style of exposing
capabilities to a model. The current implementation is an **in-process Spring
AI tool-calling integration**, not a separately exposed MCP transport server:
the model is reached through an OpenAI-compatible endpoint such as LM Studio,
and Spring AI invokes the `@Tool` methods directly inside the Kassandra
process.

The central design rule is that tools do not access the database directly.
They call Kassandra's existing secured REST API, so authorization and business
rules have the same enforcement point for the portal, integrations, and the AI
assistant.

## Basic idea

1. `ChatAgentPanel` submits the user request, its route context, and the
   current Spring Security context to `AiAssistantService`.
2. `AiAssistantService` creates a Spring AI `ChatClient` with the system
   prompt, the current conversation's memory, and all registered `@Tool`
   methods.
3. The LLM either answers directly or requests a tool call. Spring AI executes
   the selected tool, then supplies its result back to the LLM. This may repeat
   until the model produces the final answer.
4. A tool uses an authenticated REST API client. The normal REST controller,
   service, repository, and database path remains responsible for every read
   and mutation.
5. The final answer is streamed token by token to the chat panel. Tool
   activities are streamed independently so the user can see the work while
   the model is preparing its answer.

## System flow

```mermaid
flowchart LR
    User([User])
    Panel[ChatAgentPanel<br/>Vaadin component]
    Assistant[AiAssistantService<br/>Spring AI ChatClient]
    LLM[LM Studio or another<br/>OpenAI-compatible LLM]
    Tools[Tool beans<br/>Product, Version, Feature,<br/>Sprint, User, UserGroup, ACL]
    Api[Secured Kassandra<br/>REST API]
    Data[(H2 database)]
    Activity[Tool activity<br/>messages]

    User -->|question| Panel
    Panel -->|query, route context,<br/>SecurityContext| Assistant
    Assistant -->|prompt, memory,<br/>tool definitions| LLM
    LLM -->|tool call or answer tokens| Assistant
    Assistant -->|invoke selected @Tool| Tools
    Tools -->|authenticated REST request| Api
    Api <--> Data
    Api -->|DTO / result| Tools
    Tools -->|tool result| Assistant
    Tools -.->|progress| Activity
    Activity -.->|"Vaadin UI.access()"| Panel
    Assistant -->|streamed answer tokens| Panel
    Panel -->|answer and activity| User

    classDef user fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef ui fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef assistant fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef tool fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef api fill:#cffafe,stroke:#0891b2,color:#164e63
    classDef data fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
    classDef external fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef activity fill:#fce7f3,stroke:#db2777,color:#831843

    class User user
    class Panel ui
    class Assistant assistant
    class LLM external
    class Tools tool
    class Api api
    class Data data
    class Activity activity
```

### One request, including a tool call

```mermaid
sequenceDiagram
    actor User
    participant Panel as ChatAgentPanel
    participant Assistant as AiAssistantService
    participant LLM as LLM
    participant Tool as @Tool bean
    participant API as Secured REST API

    User->>Panel: Ask a question
    Panel->>Assistant: streamQuery(query, conversationId, SecurityContext)
    Assistant->>LLM: System prompt, memory, tool definitions, query
    LLM-->>Assistant: Request tool call
    Assistant->>Tool: Invoke selected @Tool method
    Tool->>API: Authenticated REST request
    API-->>Tool: Authorized result
    Tool-->>Panel: Tool activity message
    Tool-->>Assistant: Converted tool result
    Assistant->>LLM: Tool result
    LLM-->>Assistant: Final answer tokens
    Assistant-->>Panel: Flux<String>
    Panel-->>User: Progressively render answer
```

The LLM can request multiple tools and repeat the tool-result cycle before it
returns its final answer. It receives only tool descriptions and results; it
does not receive database access or an unrestricted execution environment.

## Main components

```mermaid
flowchart TB
    ChatAgentPanel
    ChatPanelSessionState
    AiAssistantService
    ChatMemory[ChatMemory<br/>per conversation ID]
    Callback[ContextPropagatingToolCallbackProvider]
    ToolContext[ToolContextHelper]
    ActivityContext[SessionToolActivityContext]
    ToolBeans[Tool beans<br/>@Tool methods]
    RestClients[Qualified REST API clients]

    ChatAgentPanel -->|restores and snapshots| ChatPanelSessionState
    ChatAgentPanel -->|"streamQuery(...)"| AiAssistantService
    AiAssistantService -->|keyed by conversation ID| ChatMemory
    AiAssistantService -->|creates| Callback
    AiAssistantService -->|passes SecurityContext and activity context| ToolContext
    ToolContext -->|installs per tool invocation| Callback
    Callback -->|invokes| ToolBeans
    ToolBeans -->|reports progress through| ActivityContext
    ToolBeans -->|uses| RestClients
    ChatAgentPanel -->|listens for progress| ActivityContext

    classDef ui fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef state fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef assistant fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef context fill:#fce7f3,stroke:#db2777,color:#831843
    classDef tool fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef api fill:#cffafe,stroke:#0891b2,color:#164e63

    class ChatAgentPanel ui
    class ChatPanelSessionState state
    class AiAssistantService,ChatMemory assistant
    class Callback,ToolContext,ActivityContext context
    class ToolBeans tool
    class RestClients api
```

### `AiAssistantService`

`AiAssistantService` is the orchestration boundary between the UI and Spring
AI. For each query it:

- obtains or creates `ChatMemory` for the conversation ID;
- augments the system prompt with the current date and configures model,
  temperature, token limit, and seed from server settings;
- exposes the registered `@Tool` methods from the product, ACL, version,
  feature, sprint, user, and user-group tool beans;
- passes the captured security context and a per-conversation activity context
  through Spring AI's `ToolContext`;
- returns a `Flux<String>` of answer tokens for the UI; and
- removes its memory and activity context when the user clears the
  conversation.

Tool callbacks are decorated with
`ContextPropagatingToolCallbackProvider`. The decorator installs context on
the thread that executes the tool and restores the previous context in a
`finally` block. This is necessary because a reactive streaming request can
run the tool on a thread other than the Vaadin request thread.

### Tool beans and REST API boundary

Tool beans such as `ProductTools` use Spring AI's `@Tool` annotation and
`@ToolParam` metadata. Their descriptions and parameter definitions become the
tool schema sent to the model. They validate required application data, report
human-readable activity, and delegate to qualified AI REST clients configured
by `ApiConfiguration`.

The captured `SecurityContext` is restored before an API client makes its
request. Consequently, the standard client authentication code can attach the
current user's token and the existing REST authorization checks decide what the
tool may read or modify. A tool call therefore has the user's permissions, not
elevated assistant permissions.

## `ChatAgentPanel`

`ChatAgentPanel` is the reusable Vaadin component that owns the visible chat
experience. It can be embedded by views and is responsible for:

- rendering the scrollable history, user identity, system notices, tool
  activity, errors, and AI response bubbles;
- accepting input through the Send button or Enter key; `Ctrl+Enter` and
  `Shift+Enter` retain a newline;
- prepending the current view's context to the submitted question so the model
  can account for the selected entities;
- ensuring the configured MCP model is loaded before it submits the query;
- capturing `SecurityContext` while on the UI thread, registering an activity
  listener, and safely applying background updates through `UI.access()`;
- rendering answer tokens incrementally, then removing model thinking markup
  from the completed answer before it is snapshotted;
- disabling Send while a request is active and restoring it after completion
  or failure;
- clearing both the rendered state and the corresponding
  `AiAssistantService` conversation; and
- notifying its host view through `onAiReply` after a successful answer, so
  a grid can refresh when an AI tool changed data.

## `ChatPanelSessionState`

`ChatPanelSessionState` is a Spring `@SessionScope` bean that preserves the
UI side of conversations across browser refreshes in the same HTTP session.
It deliberately separates conversations by route key: returning to a view
restores that view's prior discussion without mixing it with another view.

Each `ConversationSlot` contains:

| State | Purpose |
|---|---|
| `conversationId` | Stable UUID used to locate the matching server-side `ChatMemory` and activity context. |
| `messages` | Ordered, renderable message records for the UI to replay after a refresh. |

The panel calls `restoreOrStart(routeKey)` after navigation. If the slot has
messages, it reuses the slot's ID and replays them. Otherwise, it creates the
first welcome message. Clearing a conversation removes the slot, creates a
fresh one, and clears the matching server-side memory.

The snapshot includes `user`, `ai`, `system`, `tool`, and `error` messages so
the user sees the same transcript after F5. To match the assistant memory
window, only `user` and `ai` messages count toward
`AiAssistantService.MAX_MESSAGES`; the panel synchronizes access to the
message list because streamed callbacks can append messages off the original
request thread.

## Activity and answer streaming

`SessionToolActivityContext` buffers activity strings and invokes an optional
listener. `ChatAgentPanel` installs that listener before it starts the query;
the listener enters the Vaadin UI with `UI.access()`, adds a tool message, and
pushes it to the browser.

The final response uses a separate `Flux<String>` from
`AiAssistantService.streamQuery(...)`. This keeps intermediate tool progress
visible even when the model has not begun emitting answer tokens. On completion
the panel stores the cleaned final answer; on error it replaces the temporary
AI bubble with an error message and removes the activity listener.

## Security and lifecycle properties

- **No direct data access:** tools use the same REST API as the portal.
- **User-scoped authorization:** the captured security context flows into the
  tool execution thread and the REST request.
- **Conversation isolation:** memory and activity contexts are keyed by a
  random conversation ID; UI slots are additionally separated by route key.
- **Bounded UI snapshot:** only user and AI messages count against the
  `MAX_MESSAGES` cap, preserving the same effective history window as the
  assistant.
- **Explicit cleanup:** clearing a chat removes the corresponding assistant
  memory and activity context; each tool invocation restores thread-local
  state in `finally`.
