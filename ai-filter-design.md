# AI Filter Design

## Purpose

The AI filter turns a natural-language request entered in a Vaadin grid, such as
`products created this month`, into an executable predicate. The predicate is evaluated
only against the grid's already-loaded items; it does not change the REST API query or
access the database directly.

`GlobalAiFilter<T>` currently selects the JavaScript implementation. The Java
implementation remains available through `AiFilterService` as an alternative that
generates and compiles a Java `Predicate<T>`.

## Basic idea

The filter cannot safely infer the fields of arbitrary application objects. Before the
request is sent to the LLM, `GlobalAiFilter` maps each supported grid object to a
purpose-built filter DTO, for example `ProductFilterDto` or `SprintFilterDto`.
`FilterPromptRegistry` supplies the corresponding class shape, special rules, and
examples to the generator prompt.

The generated code receives two inputs:

- `entity`: one filter DTO, exposed to generated JavaScript through public getter
  methods;
- `now`: one `LocalDate`, captured when the user starts the search. Date-relative
  filters therefore evaluate consistently across every row.

An empty JavaScript request produces `return true`; an empty Java request produces a
predicate that accepts every entity.

## JavaScript implementation

### Generation and validation

`JavaScriptAiFilterGenerator` asks the configured Spring AI `ChatClient` for a
JavaScript **function body**, not a complete function. Its prompt requires the model to
use Java getters, return a boolean-compatible value, use the supplied `now` parameter,
and return exactly one `js` code block.

The generator registers `JavaScriptValidatorTools.validateJavaScript(...)` as an LLM
tool. The tool first parses the body with `JavaScriptSyntaxValidator`, then invokes
`JavaScriptExecutionValidator` using the filter DTOs and reference date carried in a
Spring AI `ToolContext`. Validation attempts are bounded by
`ToolContextHelper.FILTER_VALIDATION_MAX_ATTEMPTS`, so a model cannot validate
indefinitely.

The generator does not trust a tool call alone. After extracting the `js` fenced code
block and removing any model thinking markup, it performs the same validation locally.
On failure it keeps a conversation history, gives the reported error back to the LLM,
and allows up to three corrective responses. It fails the search if no valid body is
produced.

At filter time, `AiFilterService` wraps the body as:

```javascript
function filterEntity(entity, now) {
  // generated body
}
```

It runs that function in GraalJS once for each filter DTO. Booleans are used directly;
numbers, strings, and non-null objects follow JavaScript truthiness. A row that raises
an execution error is excluded rather than aborting the entire grid filter.

### JavaScript flow

```mermaid
sequenceDiagram
    actor User
    participant UI as GlobalAiFilter
    participant Service as AiFilterService
    participant Generator as JavaScriptAiFilterGenerator
    participant LLM as ChatClient / LLM
    participant Validator as JavaScriptValidatorTools
    participant Graal as GraalJS
    participant Grid as ListDataProvider

    User->>UI: Enter natural-language request
    UI->>UI: Capture now and map grid items to filter DTOs
    UI->>Service: parseQuery(request, entity type, JAVASCRIPT, DTOs, now)
    Service->>Generator: generateFilter(...)
    Generator->>LLM: Prompt with DTO schema, examples, and validation tool
    loop Model validation, bounded per generation
        LLM->>Validator: validateJavaScript(function body)
        Validator->>Graal: Parse body, then execute against a sample DTO
        Graal-->>Validator: OK or diagnostic
        Validator-->>LLM: Validation result
    end
    LLM-->>Generator: js fenced function body
    Generator->>Graal: Local syntax and execution validation
    alt Invalid body and retries remain
        Graal-->>Generator: Diagnostic
        Generator->>LLM: Request corrected body with diagnostic
    else Valid body
        Generator-->>Service: Function body
        Service-->>UI: Function body
        loop Each grid item
            UI->>Graal: Execute filterEntity(filter DTO, now)
            Graal-->>Grid: Include or exclude row
        end
    end
```

### GraalJS boundary

Both validation and execution use restricted GraalJS contexts:

- host access is limited to public members;
- only selected `java.lang`, `java.time`, `Status`, and `OffDayType` classes may be
  looked up;
- file I/O, environment access, native access, new threads, and polyglot access are
  disabled;
- a 200-statement resource limit constrains each evaluation.

The syntax validator is stricter still: it parses with no host access and does not
execute the function. Execution validation runs the first available DTO to quickly
catch incorrect getters, null handling, and type mistakes. The production filter
evaluates every displayed row.

## Java implementation

`JavaAiFilterGenerator` uses the same prompt registry and `ChatClient`, but requests a
Java method body for `boolean test(EntityType entity)`. It removes thinking markup,
extracts the Java code block, and hands the body to `JavaFilterCompiler`.

The compiler creates a uniquely named `GeneratedFilterN` class in memory. The class
implements `Predicate<EntityType>`, receives the captured `LocalDate now`, imports the
DTO type and supported Java utility/time classes, and inserts the generated method
body into its `test` method. `JavaCompiler` compiles the source with annotation
processing disabled; `DynamicClassLoader` then loads the class from the generated byte
array and exposes it as a predicate.

If compilation fails, `JavaCompilationException` turns the compiler diagnostics into
feedback for the model. `JavaAiFilterGenerator` retries generation up to five times
with the previous code and diagnostics. Runtime exceptions from one generated
predicate evaluation produce `false` for that entity.

```mermaid
sequenceDiagram
    participant Service as AiFilterService
    participant Generator as JavaAiFilterGenerator
    participant LLM as ChatClient / LLM
    participant Compiler as JavaFilterCompiler
    participant Loader as DynamicClassLoader

    Service->>Generator: generatePredicate(request, entity type, now)
    Generator->>LLM: Request Java test method body
    LLM-->>Generator: java fenced body
    Generator->>Compiler: compileFilter(body, entity type, now)
    Compiler->>Compiler: Build GeneratedFilterN source in memory
    Compiler->>Compiler: Compile with JavaCompiler
    alt Compilation fails
        Compiler-->>Generator: JavaCompilationException diagnostics
        Generator->>LLM: Retry with code and diagnostics
    else Compilation succeeds
        Compiler->>Loader: Load generated bytecode
        Loader-->>Compiler: Generated Predicate
        Compiler-->>Service: Predicate<T>
    end
```

## Component relations

```mermaid
classDiagram
    class GlobalAiFilter~T~ {
        -Grid~T~ grid
        -AiFilterService aiFilterService
        -String entityType
        +performSearch()
    }
    class AiFilterService {
        -JavaScriptAiFilterGenerator javaScriptGenerator
        -JavaAiFilterGenerator javaGenerator
        +parseQuery(...)
        +parseQueryToPredicate(...)
        +applyJavaScriptSearchQuery(...)
    }
    class AiFilterGenerator {
        <<interface>>
        +generateFilter(...)
        +getFilterType()
    }
    class JavaScriptAiFilterGenerator
    class JavaAiFilterGenerator
    class FilterPromptRegistry
    class JavaScriptValidatorTools
    class JavaScriptSyntaxValidator
    class JavaScriptExecutionValidator
    class JavaFilterCompiler

    GlobalAiFilter --> AiFilterService
    AiFilterService --> JavaScriptAiFilterGenerator
    AiFilterService --> JavaAiFilterGenerator
    AiFilterGenerator <|.. JavaScriptAiFilterGenerator
    AiFilterGenerator <|.. JavaAiFilterGenerator
    JavaScriptAiFilterGenerator --> FilterPromptRegistry
    JavaAiFilterGenerator --> FilterPromptRegistry
    JavaScriptAiFilterGenerator --> JavaScriptValidatorTools
    JavaScriptValidatorTools --> JavaScriptSyntaxValidator
    JavaScriptValidatorTools --> JavaScriptExecutionValidator
    JavaAiFilterGenerator --> JavaFilterCompiler
```

## Caching

The AI filter has **no result, prompt, generated-code, or compiled-class cache**. Every
non-empty search starts a new LLM generation, and JavaScript functions are defined in
a fresh GraalJS context for each filter operation. The Java path loads each generated
class from its own in-memory class loader.

This is intentional in the current implementation: the prompt is tied to the current
entity type, reference date, and—on the JavaScript path—the actual DTO list used for
execution validation. A cache would need a key that includes all of that context and a
clear invalidation policy when grid data, model settings, or prompt definitions change.
The narration WAV cache is a separate subsystem, documented in
[Narration Design](narration-design.md), and is not used by AI filtering.
