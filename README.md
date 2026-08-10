# dioxus-genai-chat

`dioxus-genai-chat` is a Rust workspace with:

- a reusable library crate that provides a configurable Dioxus + Bulma chat surface
- transcript/message models that support text, markdown, progress, tool calls, and tool results
- per-message action buttons — copy, delete, or custom — revealed on hover in a
  modern ghost-icon style (see [Message actions](#message-actions))
- conversion helpers that turn transcript data into `genai::chat::ChatRequest`
- a small demo binary to exercise the transcript/configuration pipeline

## Workspace layout

- `dioxus-genai-chat/`: library crate
- `demo/`: demo binary crate

## Message actions

Every message bubble can carry a row of small action buttons (copy, delete,
custom), revealed on hover / keyboard focus and always visible on touch
screens:

- **Copy** is built in: it copies the message's plain-text form
  (`ChatMessagePayload::copy_text` — raw markdown for markdown messages,
  summary + steps for reasoning, name + args for tool calls, …) to the
  clipboard and flashes a ✓ confirmation on the button. The
  `on_message_action` event is still emitted so hosts can react.
- **Delete** and **Custom** actions are surfaced through `ChatSurface`'s
  `on_message_action` handler; the host owns the data and removes/updates the
  message in response (the surface is controlled).

Attach actions per message with `ChatMessage::with_actions` /
`ChatTranscript::push_with_actions`, or set `default_message_actions` on the
surface to show the same actions on every message that doesn't declare its
own:

```rust
ChatSurface {
    transcript: transcript(),
    default_message_actions: vec![MessageAction::copy()], // copy on everything
    on_message_action: |event: MessageActionEvent| {
        match event.action.kind() {
            MessageActionKind::Copy => { /* clipboard handled by the library */ }
            MessageActionKind::Delete => {
                if let Some(id) = &event.message_id {
                    transcript.write().messages.retain(|m| m.id.as_ref() != Some(id));
                }
            }
            MessageActionKind::Custom => { /* your action */ }
        }
    },
    // …
}
```

Custom actions carry a stable `id`, an optional icon, and a
`ControlStyle::Primary`/`Danger` emphasis for the hover state.
`MessageActionEvent` includes the message's `id` (when set via
`ChatMessage::with_id`) and its transcript index.

## Run tests

```bash
cargo test --workspace
```

## Run demo

The demo launches the full Bulma chat UI (`ChatSurface`) with a sample transcript.

### Desktop (no extra tooling)

```bash
cargo run -p demo
```

This builds the desktop renderer and opens a native window. No `dioxus-cli` required.

### Hot reload (dioxus-cli)

```bash
# Install the CLI with --locked to avoid a transitive dependency build failure
# (a plain `cargo install dioxus-cli` resolves an incompatible git2/auth-git2 pair)
cargo install dioxus-cli --locked

# Desktop, with hot reload
dx serve --platform desktop

# Web, in a browser at http://127.0.0.1:8080
dx serve --platform web --no-default-features --features web
```

> **About the web target:** `genai` depends on `tokio` networking features that
> do not build on `wasm32-unknown-unknown`, so it is an optional feature
> (`dioxus-genai-chat/genai`, on by default). The web build disables it via
> `--no-default-features --features web`; the chat UI renders the same, but the
> `ChatTranscript::to_genai_request` helper is only available with `genai`
> enabled (i.e. on desktop/native).
