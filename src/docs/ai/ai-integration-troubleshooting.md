## AI integration troubleshooting

## Start here

In Freeplane 1.13.6 and later, open **Preferences → Plugins → AI**,
click **Configure** beside **AI providers** and select the account
on the left. Check the service address, key and model list. Click
**OK** in both dialogs to apply changes. See
[Configuring AI providers](configuring-ai-providers.md) for examples.

In the AI panel, check the selected account and model, thinking
effort and temperature. If a tool is missing, check **AI tool
availability** in AI Preferences.

For prompts, editor attachment, AI-owned script review, and formula
editing features, use Freeplane `1.13.3` or later.

## Benefits and risks

Benefits:

- this page helps you diagnose configuration and permission problems,
- it can help you avoid enabling stronger AI features by guesswork.

Risks:

- some fixes involve enabling stronger permissions,
- when a fix requires editing, formula authoring, script execution, or
  MCP, re-read the corresponding feature page before enabling it.

## Messages you may see

- `No AI provider is configured.` Check **Service address**. A blank
  address disables the account. A missing required key prevents
  discovery and chat, even if you saved the account successfully.
- `Select an AI model before running a request.` Choose an account
  and model in the AI panel.
- `Select an available AI model.` or
  `Select an available AI model before running this prompt.` The saved
  account or model may no longer be available. Select a replacement
  in chat or edit the saved prompt or profile.
- `Provider settings were not loaded because this preferences file has no configuration UUIDs.`
  The file uses the older provider fields. Upgrade the original
  installation and save its preferences again, or add the accounts
  manually. Other preferences can still load.

## A model is missing

1. If accounts look identical, enable **Show provider name in model
   selector** in AI Preferences.
2. Check **Models** and **Discovery URL**. A blank URL leaves only
   exact IDs available. With discovery enabled, adding a wildcard
   makes even exact IDs subject to discovery and filtering.
3. Check the [capability source](configuring-ai-providers.md#check-model-capabilities).
   A private model may be absent from the default OpenRouter catalog.
   Choose **None** to skip the extra check and review the **Discovery
   filter**, which still applies.
4. For Ollama, check that you have pulled the model and that
   `/api/show` reports both `completion` and `tools`. Freeplane skips
   the model if that request fails.

## Connection or authentication fails

- **Connection error** — Check that the server is running and verify
  the protocol, host, port and base path. For local Ollama, try
  `http://localhost:11434`. Clear **API key required** only if the
  server accepts requests without a key.
- **Unauthorized or forbidden** — Verify the address and the key for
  that account. Clearing **API key required** still sends a supplied
  key. Discovery receives the key only if its URL has the same scheme,
  host and effective port as the service.
- **Missing key after loading preferences or an interrupted save** —
  Preferences exports exclude API keys. Freeplane also treats a key
  as missing if its saved records disagree. Check the destination
  before re-entering the key.

## Prompts and profiles

If you cannot find saved prompts or assistant profiles:

1. Open `Tools > Open user directory`.
2. Check these files:
   - `ai-prompts.json`
   - `ai-assistant-profiles.json`

If prompts do not behave like normal chat, that may be expected:

- prompts are separate from assistant profiles,
- shown prompts open their own chat,
- hidden prompts do not stay as visible saved chats,
- leading slash prompt references in normal chat substitute only the
  saved prompt text and ignore the prompt's saved visibility, model,
  thinking-effort, temperature, and tool settings.

## Formula editing is missing or not offered

If AI does not offer formula editing:

- check `AI tool availability`,
- enable `AI may edit formulas`.

Formula editing is gated separately from ordinary AI editing.

## AI-owned script review behaves differently than expected

If an AI-owned script waits for you instead of running immediately,
check `AI-owned script execution policy`.
For the full behavior and risk model, see
[AI-owned script execution](ai-owned-script-execution.md).

- `Shown, user must press Run`
  - opens the review dialog and waits for your decision.
- `Hidden, AI may run directly`
  - allows direct execution.

If you see a popup with a script result, that popup may have been
created by the script itself rather than by the AI-owned review dialog.
Prefer `return` or `println` in scripts when you do not want UI popups.

## Formula execution fails while editing

If formula execution fails with a message about blocked execute calls,
check the formula-plugin setting `Block formula map edits`.

When enabled, formulas that try to apply map edits during evaluation or
validation can fail by design.

This is especially relevant if a formula tries to create nodes or make
other map changes.

## Editor attachment and AI repair

If the `AI` button in `Formula Editor` or `Edit script` does not behave
as expected:

- check that you are using Freeplane `1.13.3` or later,
- check `Attached editor chat mode`,
- if formula or attached-script repair is offered after a failure,
  remember that the repair request is optional and starts only if you
  choose it.

## MCP not working

If another local AI app cannot use Freeplane through MCP:

- enable `AI MCP server enabled`,
- check `AI MCP server port`,
- check `MCP token`,
- ensure your client sends the token using one supported header:
  `Authorization: Bearer <MCP token>` (preferred) or
  `X-Freeplane-MCP-Token: <MCP token>` (legacy).
- if your client sends both headers, ensure both token values are
  identical.

If port is in use, choose another port and restart the server.

Important: if `MCP token` was empty, the first client request can fail
because Freeplane generates a token at that moment. Copy the generated
token and try again.

Also remember that some MCP-assisted editing features depend on the
current AI settings. If formula-related editing is missing, re-check
`AI tool availability` and `AI may edit formulas`.

## Scripts asking AI

If you are troubleshooting Groovy scripts that call AI, see
[Asking AI from scripts](../scripting/Asking_AI_from_scripts.md).

For asynchronous callbacks, `println` output is routed back to the
originating script output target when one exists. Non-editor script runs
without a durable output target do not create a new script editor window
only to display callback output.

## Quick success checklist

Use this after changes or upgrades:

- `Chats` dialog can `Delete` selected recent entries.
- profile-based workflows run consistently for branch text tasks.
- prompt runs work in the expected shown or hidden mode.
- note summarization works for long notes, including notes manually
  extracted from PDFs.
- decision drafting workflows are usable in daily map work.
- formula editing appears only when the relevant settings allow it.
