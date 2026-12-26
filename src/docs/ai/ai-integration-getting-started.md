## AI integration: getting started

AI integration is available starting with Freeplane version `1.13.1`.

Prompts, model parameters, editor attachment, AI-owned script review,
formula editing and AI requests from scripts require Freeplane
`1.13.3` or later. The provider setup below applies to
**Freeplane 1.13.6** and later.

## Benefits and risks

Benefits:

- AI can summarize, rewrite, inspect, and help edit map content faster.
- Prompts, profiles, formulas, and scripts can make repeated tasks
  easier.

Risks:

- Depending on your provider and setup, map content sent to AI may
  leave your machine.
- Model output can be wrong, misleading, or influenced by map content.
- Higher-permission features such as editing, formula authoring,
  script execution, and MCP increase risk and should be enabled
  deliberately.

For the higher-risk features, read
[AI formulas and script editing](ai-formulas-and-script-editing.md)
and [Model Context Protocol server](model-context-protocol-server.md)
before enabling them.

### Configure AI in Preferences

Open **Preferences → Plugins → AI**. You can also open AI Preferences
from the AI panel menu. Click **Configure** next to **AI providers**.

![AI providers row with Configure and Show provider name in model selector checked](../images/ai-providers-preferences.png)

In **Configure providers**, click **Select provider**. Here are two
common setups.

- **OpenRouter** — Choose **OpenAI-compatible → OpenRouter**.
  Enter your **API key** and leave the other settings unchanged.
- **Local Ollama** — Start Ollama and pull a model that supports text
  and tool calls. Choose **Ollama** and enter `http://localhost:11434`
  as the **Service address**. Clear **API key required** if your
  server accepts requests without a key.

Click **OK** in Configure providers, then **OK** in Preferences.
Open the AI panel and select a model. If the list is empty, see
[AI integration troubleshooting](ai-integration-troubleshooting.md).

See [Configuring AI providers](configuring-ai-providers.md) for
OpenAI, Gemini, Requesty, custom services, multiple accounts and
settings supplied as JSON.

### Important AI controls

The following settings matter for most current AI workflows:

- `AI tool availability`
  - `Disabled`: no general AI tools
  - `Reading`: AI can inspect map content without changing it
  - `Editing`: AI can also make normal map edits
  - `Script execution`: AI can also work with AI-owned scripts and code
    editing features
- `AI may edit formulas`
  - separately allows AI to help author formulas when general tool
    availability is high enough
- `AI-owned script execution policy`
  - controls whether AI-owned scripts are shown for review or may run
    directly without user review
- `AI chat shows tool calls`
  - shows AI and MCP tool activity in chat
- `AI thinking effort`
  - sets the default provider-independent thinking level where the
    selected provider/model supports it
- `AI temperature`
  - sets the default temperature; `Model default` sends no temperature
    value to the provider

![AI preferences](../images/ai-preferences.png)

### Send your first AI chat message

1. Open the `AI` panel.
2. Type a request in the input area.
3. Use `Send` or press `Command/Ctrl + Enter` to start the request.
4. Use `Cancel` to stop an active request.

Helpful chat controls:

- `New chat`: start a clean live chat.
- `Chats`: open the chat list dialog.
- `Edit profiles...`: open profile management.
- `AI profile`: shows or selects the active profile.
- model selector: selects the provider/model used by ordinary chat
  requests.
- thinking-effort selector: sets the default thinking effort used by
  ordinary chat requests.
- `Temperature` in the AI panel menu: sets the default temperature used
  by ordinary chat requests.

### Next steps

- Continue with workflow patterns in
  [AI chat workflows](ai-chat-workflows.md).
- Learn how prompts and profiles differ in
  [AI prompts and profiles](ai-prompts-and-profiles.md).
- Learn about editor attachment, formulas, and script editing in
  [AI formulas and script editing](ai-formulas-and-script-editing.md).
- Learn about direct AI-owned script execution in
  [AI-owned script execution](ai-owned-script-execution.md).
- For remote tool access, see
  [Model Context Protocol server](model-context-protocol-server.md).
  MCP is disabled by default and should be enabled only when needed,
  for example when using Freeplane from local MCP-capable tools such as
  Claude Desktop or Codex App.
- For diagnosis, see
  [AI integration troubleshooting](ai-integration-troubleshooting.md).
- If you write Groovy scripts and want them to call AI, see
  [Asking AI from scripts](../scripting/Asking_AI_from_scripts.md).
