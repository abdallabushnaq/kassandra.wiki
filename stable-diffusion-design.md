# Stable Diffusion Design

## Purpose

Kassandra uses a local Stable Diffusion WebUI-compatible service to create visual
assets from text prompts. It is an optional enhancement: users can generate,
preview, upload, and accept images while editing an entity, but the application
continues to work when the service is unavailable.

The generated assets are:

- user avatars;
- product avatars and header images;
- feature avatars and header images; and
- sprint avatars and header images.

Every generated asset is persisted with the entity. Stable Diffusion is used at
generation time only; it is not required to display an image that was previously
accepted and saved.

## Stable Diffusion in brief

Stable Diffusion is a latent-diffusion model. It begins with random noise in a
compact latent representation and iteratively removes noise until the latent
matches the supplied text prompt. A decoder then turns the final latent into a
PNG image.

The prompt directs what should be present. A negative prompt directs what should
be avoided. The sampler, number of steps, CFG scale, seed, and selected model
affect the result:

| Setting | Role in Kassandra |
| --- | --- |
| Prompt | Describes the avatar or panoramic header image. Entity defaults include the entity name. |
| Negative prompt | Excludes unwanted content; the user can edit it before generating. |
| Model | The configured WebUI checkpoint is selected before an image request. |
| Sampler and steps | Control the denoising method and iteration count. Defaults are `DPM++ 2M Karras` and 20 steps. |
| CFG scale | Controls how strongly the result follows the prompt. The default is 7.0. |
| Seed | Reproduces the random starting point. A random seed is used for a new light asset; its seed is reused for the matching dark header. |

`StableDiffusionService` calls the WebUI API at the configured
`stable-diffusion.api-url` (by default, `http://localhost:7861`). It checks
availability through `GET /internal/ping`, selects the configured checkpoint,
then sends a `POST /sdapi/v1/txt2img` request. The service decodes the returned
base64 PNG, records the returned seed, and produces both the original image and
a display-sized image.

```mermaid
flowchart LR
    Prompt["Prompt + negative prompt<br/>model, sampler, steps, CFG, seed"] --> Noise["Random latent noise"]
    Noise --> Denoise["Iterative denoising<br/>guided by text"]
    Prompt --> Denoise
    Denoise --> Latent["Final latent"]
    Latent --> Decode["VAE decoder"]
    Decode --> Png["PNG image"]

    classDef input fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef process fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef output fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class Prompt,Noise input;
    class Denoise,Latent,Decode process;
    class Png output;
```

## Kassandra components

| Component | Responsibility |
| --- | --- |
| `StableDiffusionConfig` | Supplies the API URL, model, sampler, step count, CFG scale, timeouts, generation size, avatar output size, and theme background colours. Server settings can override property defaults. |
| `StableDiffusionService` | Owns the WebClient integration, WebUI availability check, checkpoint selection, `txt2img` request, progress polling, image decoding, resizing, vertical header cropping, and programmatic fallback images. |
| `AvatarService` | Provides avatar- and header-specific operations over `StableDiffusionService`, including theme variants and graceful fallbacks. |
| `ImagePromptDialog` | Lets a user edit prompts, generate or upload light and dark avatars and headers, inspect progress, and accept the selected assets. |
| `ProductDialog`, `FeatureDialog`, `SprintDialog`, and `UserProfileView` | Open the image dialog, retain the accepted image bytes and generation metadata, compute hashes, and persist the assets through the resource API. |
| `*AvatarDAO` | Persists avatar data, including the original image, display image, prompts, negative prompts, and light/dark header images where applicable. |
| `AvatarProxyController` and `DarkAvatarProxyController` | Serve persisted PNGs to the Vaadin frontend through public proxy URLs with long-lived cache headers. |

## Avatar generation

The editing UI displays the image-generation action only when
`StableDiffusionService.isAvailable()` succeeds. The image prompt dialog creates
separate light and dark columns. Each column supports its own prompt, negative
prompt, preview, upload, download, and regeneration controls.

For an AI-generated avatar, Kassandra requests a square image at least as large
as the configured `generationSize` (512 pixels by default), then resizes it to
`avatarOutputSize` (256 pixels by default). It retains both versions:

- the original is used as the source for future edits and regeneration;
- the resized PNG is the asset delivered to the UI.

Default prompts are tailored to the entity:

- **Users** receive a user-avatar prompt.
- **Products** and **features** use app-icon prompts and the
  `vector_game_icons` LoRA.
- **Sprints** use a sprint-specific icon prompt.

The user can replace those defaults before generation. Accepted images retain
the prompt and negative prompt that produced them, allowing the dialog to reopen
with the last settings instead of discarding the generation context.

If the service is unavailable, a request fails, or the user creates an entity
without selecting an image, `StableDiffusionService` can produce a deterministic
fallback PNG. It uses a themed background, a dotted border, and, where
applicable, an icon from `META-INF/resources/ui/icons`. This provides a usable
avatar without a running image-generation service.

## Project, feature, and sprint headers

Products, features, and sprints can also have a header image. Headers are
generated from a separate, panoramic prompt such as “panoramic view of
&lt;entity name&gt;, web page header, detailed, high resolution.”

Stable Diffusion generates a 1024 x 512 image because that aspect ratio is more
reliable than directly synthesizing a 48-pixel-tall strip. `AvatarService`
crops the vertically centred 1024 x 48 region from that generated image. The
cropped PNG is the header stored for display.

The header generation flow is independent of the avatar flow in the dialog:
users may regenerate, upload, or accept either asset. A header has light and
dark variants and stores the prompt used for each variant. If header generation
fails, `AvatarService` returns a programmatic default header rather than
blocking the edit operation.

## Light and dark mode

Kassandra stores two image variants rather than relying on CSS filters. This
avoids poor contrast, unsuitable transparent backgrounds, and washed-out
colours when the Vaadin Lumo theme changes.

| Variant | Intended background | Selection behaviour |
| --- | --- | --- |
| Light | White by default (`stable-diffusion.avatar-light-background-color`) | The normal avatar/header proxy URL returns the light asset. |
| Dark | `#242323` by default (`stable-diffusion.avatar-dark-background-color`) | A dark Lumo theme selects the dark proxy URL when a dark hash exists. Otherwise it falls back to the light asset. |

Avatar prompts append either `simple white background` or `simple dark
background`. Light and dark headers use separate prompts. To preserve visual
continuity between a light header and its dark companion, the dark header
generation reuses the seed returned by the light-header request.

The separate proxy controllers mirror this distinction:

- `/frontend/avatar-proxy/...` serves light avatars and headers;
- `/frontend/dark-avatar-proxy/...` serves dark avatars and headers.

## Persistence and caching flow

Generation output is persisted with the user, product, feature, or sprint; it
is not an in-memory generation cache. Each entity DTO has light and dark avatar
hashes, and products, features, and sprints also have light and dark header
hashes. The dialog computes each hash from the display PNG before it updates
the entity.

The hash becomes the `h` query parameter of the image URL. Proxy responses use
`Cache-Control: public, max-age=31536000, immutable`. Therefore a browser can
cache an image for one year safely: accepting a replacement produces a new hash
and hence a new URL. The old URL remains immutable, while the frontend requests
the new URL after refreshing the entity data.

```mermaid
flowchart TD
    User["User edits a user, product,<br/>feature, or sprint"] --> Dialog["ImagePromptDialog"]
    Dialog --> Check{"Stable Diffusion<br/>available?"}
    Check -->|Yes| SD["StableDiffusionService<br/>WebUI txt2img request"]
    Check -->|No or generation failure| Fallback["Programmatic fallback<br/>PNG"]
    SD --> Result["Original PNG + resized PNG<br/>prompt, negative prompt, seed"]
    Fallback --> Result
    Result --> Accept["User accepts image variants"]
    Accept --> Persist["Resource API and *AvatarDAO<br/>persist PNG bytes and metadata"]
    Persist --> Hash["Compute SHA hash<br/>on display PNG"]
    Hash --> Entity["Entity stores light/dark<br/>avatar and header hashes"]
    Entity --> URL["Theme-aware proxy URL<br/>?h=asset-hash"]
    URL --> Proxy["AvatarProxyController or<br/>DarkAvatarProxyController"]
    Proxy --> Browser["Browser cache<br/>one year, immutable"]

    classDef ui fill:#dbeafe,stroke:#2563eb,color:#172554;
    classDef generation fill:#fef3c7,stroke:#d97706,color:#451a03;
    classDef storage fill:#ede9fe,stroke:#7c3aed,color:#2e1065;
    classDef cache fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class User,Dialog,Accept ui;
    class Check,SD,Fallback,Result generation;
    class Persist,Hash,Entity storage;
    class URL,Proxy,Browser cache;
```

## Operational behaviour

The Stable Diffusion service is intentionally optional. Image-generation
controls warn users when the configured service cannot be reached, while saved
assets and programmatic defaults remain available. Image requests use the
configured request timeout; checkpoint loading has a separate, longer timeout
because a model switch can take several minutes.

Progress callbacks poll the WebUI while a generation is active. The dialog runs
generation away from the Vaadin UI thread and uses `UI.access(...)` to update
the progress bar, preview, buttons, and notifications safely.
