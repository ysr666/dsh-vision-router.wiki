# Routing

English · [中文](Routing.zh)

How an image turn reaches a vision model while DeepSeek stays the brain. The short version: the **lower-right chat picker selects the brain** (the conversation model); the **vision backend chain in Settings selects the eyes**. An image turn is an ordinary tool-calling turn — the agent drives the vision tools itself.

## Why the “+ Auto Vision” group exists

DSH's send-time admission (`prompt` RPC) runs before any plugin and rejects image messages when the current session model declares no image input. The stock DeepSeek adapter hard-codes `inputModalities: ["text"]`, and this cannot be changed through settings. The plugin therefore registers admission wrappers:

- same-name **“+ Auto Vision” model groups** for the enabled provider/model entries — each declares image input so the message passes admission;
- behind that entry, the agent drives the vision tools itself; the wrapper is the entry ticket, not the vision engine.

A rejection of the form “the current model does not support images” therefore means the chat still uses the original text-only group — a model-entry selection issue, not a broken vision backend.

## Auto-vision model groups

`autoWrapProviders` is on by default. The plugin discovers the provider/model entries currently enabled under **Settings → Models** and registers a same-name “+ Auto Vision” model group for them:

```text
opencode-go                 ← original model group, unchanged
opencode-go + Auto Vision   ← choose this when sending images
```

- **The original group is never changed** — choose the auto-vision group for images, or keep using the original group for plain text.
- DSH `llm/adapters-updated` events are synced live: adding/removing models or changing wrapper scope needs no restart.
- Custom/third-party routes (opencode etc.) are auto-wrapped by default; the official `deepseek-official` route is handled separately (see [Stealth mode](#stealth-mode)).

## Manual wrapper scope

`wrappedProviders` is an **optional manual scope control**, not a required setup step. Use it only when:

1. automatic wrapping is off and you want to pick which provider/models receive an auto-vision entry; or
2. automatic wrapping stays on but one provider should expose only selected models in its “+ Auto Vision” group.

The settings card uses provider + model dropdowns; an empty model means every model on that route. Add multiple rows to select multiple models. Changes apply immediately with no restart.

## Stealth mode

Stealth mode is **off by default** (explicit opt-in since issue #34). With it off, the official `deepseek-official` route stays untouched and image turns go through the visible “DeepSeek + 自动识图” wrapper entry in the picker.

With stealth on, the plugin takes over the official `deepseek-official` route: the model picker looks exactly like stock (same DeepSeek group, same model names), but each entry is the auto-vision wrapper that declares image input and delegates text turns to a rebuilt native DeepSeek adapter (same `llm-deepseek` settings section and credentials). Old sessions keep working through the hidden `deepseek-vision` alias. The takeover requires the stock row to be absent — disable it in your profile patch layer (`~/.dsh/profiles/<profile>/cordis.patch.yml`):

```yaml
- id: llm-deepseek
  name: '@deepseek-ai/dsh-llm-deepseek'
  disabled: true
```

With the stock row present, the plugin falls back to the visible wrapper entry. Conversely, with stealth off but the stock row still disabled, the plugin performs a keep-alive takeover so the DeepSeek models don't vanish (the settings card explains this); to restore the fully official route, flip the `disabled` above back to `false` and restart.

> Stealth mode **only affects the official DeepSeek route**. Custom/third-party routes such as opencode are auto-wrapped into “+ Auto Vision” groups by default.

## Legacy whole-turn routing

`routing: true` restores the original whole-turn behavior: the image turn is answered by the vision chain itself (one-shot answer), and `reverseRouting` sends text turns back to `textProvider`. In this mode the chain walks only `provider + fallbacks` — `httpProviders` (including the free fallback) do not participate.

The default `routing: false` (tools-first) is recommended: the agent drives the tools itself and can keep operating on the image across as many steps as the task needs, and every configured backend — user models, local backends, custom HTTP endpoints and the free fallback — participates.
