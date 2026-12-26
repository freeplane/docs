# Configuring AI providers

For **OpenAI**, **OpenRouter**, **Requesty** or **Gemini**, you usually
only need your API key. Starting with version 1.13.6, Freeplane fills
in the service address and finds compatible models for you.

## Connect your account

1. Open **Preferences → Plugins → AI** and click **Configure** beside
   **AI providers**.
2. Click **Select provider**. Choose **OpenAI**, **OpenRouter** or
   **Requesty** under **OpenAI-compatible**, or choose **Gemini**
   directly.
3. Enter your **API key**. Leave the other settings as they are.
4. Click **OK** in **Configure providers**, then **OK** in Preferences.
5. Open the **AI** panel and select a model.

[![OpenRouter with the service address filled in and the API key field ready for your key](../images/ai-provider-openrouter.png)](../images/ai-provider-openrouter.png)

If no models appear, see [A model is missing](ai-integration-troubleshooting.md#a-model-is-missing).

## Use local Ollama

Start Ollama and pull a model that supports text and tool calls.
In **Select provider**, choose **Ollama**. Enter `http://localhost:11434`
as the **Service address**. If your server accepts requests without
a key, clear **API key required**. Leave the other settings unchanged,
click **OK** in both dialogs and select a model in the **AI** panel.

## Use two accounts with the same provider

For example, to keep work and personal OpenRouter accounts separate,
select your existing account on the left and set **Display name** to
`Work`. Choose **Select provider → OpenAI-compatible → OpenRouter →
Add another**. Name the new account `Personal`, enter its key and
click **OK** in both dialogs.

![OpenRouter submenu with Add another highlighted](../images/ai-provider-menu.png)

The model selector shows the account name by default, so you can
tell which account you are using even when both offer the same model.
Renaming an account keeps your saved selections.

## Paste a configuration as JSON

Your AI provider may offer a ready-to-use JSON configuration for
Freeplane. Even if the provider is missing from **Select provider**,
you can copy and paste the configuration to fill in the settings
automatically. You don't need to edit the JSON.

1. Copy the complete JSON configuration from your provider.
2. In **Preferences → Plugins → AI**, click **Configure** beside
   **AI providers** and choose **Select provider → Paste JSON…**.
3. Paste the JSON and click **OK**.
4. Check that you trust the service and model catalog addresses.
   If a key is required, enter it separately in **API key**.
5. Click **OK** in both dialogs and select a model in the **AI** panel.

[![Paste JSON dialog with a configuration from the fictional provider ExampleAI](../images/ai-provider-paste-json.png)](../images/ai-provider-paste-json.png)

**Paste JSON…** creates a new account. To apply new settings to an
existing account, use [Update from JSON…](#update-an-account-from-json).

## Advanced

Use these settings if you run a [custom service](#connect-a-custom-service),
want to [limit the model list](#choose-which-models-to-offer) or need to
[write your own JSON configuration](#write-a-json-configuration).

### Connect a custom service

For another OpenAI-compatible service, choose **OpenAI-compatible →
Custom**. Enter the provider's base URL in **Service address**.
Freeplane adds the chat path. Enter your key or clear **API key required**
if the service accepts requests without one. A key in the field is
still used even when the box is unchecked.

**For a private server**, check [where Freeplane looks up model capabilities](#check-model-capabilities)
before saving. Custom uses the OpenRouter catalog by default. If you
know the exact model ID, enter it alone in **Models** to skip catalog
requests.

### Change or reset a service address

The reset button restores the selected provider's default address.
For Custom and Ollama this is blank. A blank address disables the account.

If a key is present, Freeplane asks **Delete the API key?** when you
add or clear an address or change its origin (scheme, host or effective
port). **Yes** accepts the change and clears the key. **No** keeps the
old address and key. Changing only the path keeps the key. Discovery
receives the key only at the chat service's origin.

### Choose which models to offer

Leave **Models** empty for automatic discovery. To limit the list,
separate IDs or patterns with commas or new lines. Matching covers
the entire ID and is case-sensitive. `*` matches zero or more
characters and `?` matches one.

| Models | With discovery enabled | With a blank Discovery URL |
| --- | --- | --- |
| Empty | All eligible models | No models |
| `alpha, beta` | Both IDs without discovery or capability checks | Both IDs |
| `chat-*` | Eligible IDs matching the pattern | No models |
| `chat-*, special` | Eligible IDs matching either entry | Only `special` |

**Discovery URL** normally follows the service address, adding
`/models` or, for Ollama, `/api/tags`. An address you enter stays
fixed. Clear it to pause discovery while retaining your filters and
headers. Reset it to follow the service address again.

### Check model capabilities

Freeplane applies the **Discovery filter** first. **Capability source**
determines which checks follow. Freeplane uses only the selected source.

| Capability source | What it checks | Default for |
| --- | --- | --- |
| **Discovery response** | Uses the discovery filter alone. At least one condition is required. | OpenRouter, Requesty |
| **OpenRouter** | Keeps only models that also pass the OpenRouter catalog filter. | OpenAI, Gemini, Custom |
| **Ollama model details** | Checks `/api/show` for both `completion` and `tools`. | Ollama |
| **Supplementary metadata** | Checks a second catalog using a URL and at least one filter condition you supply. | — |
| **None** | Keeps the discovery filter and skips additional checks. | — |

The OpenRouter source contacts `https://openrouter.ai/api/v1/models`
by default. To use only your server's catalog, point **Discovery URL**
at that server and select **Discovery response** with a suitable filter,
or **None**.

**Model ID prefix** applies only to lookups in a second catalog.
For example, with `openai/`, Freeplane looks up `gpt-example` as
`openai/gpt-example`. Use `gpt-example` in Models, chat and scripts.

### Edit filters and headers

[![OpenRouter discovery settings with filters for text output and tool support](../images/ai-provider-discovery.png)](../images/ai-provider-discovery.png)

Each model must match every condition in the filter. For example,
OpenRouter requires both text output and tool support. To include
text models without tools, select **None** under **Capability source**
and delete the `supported_parameters` row. Choosing **None** alone
leaves both conditions active.

Use **Add** or **Delete** to change the rows. The reset button restores
that table's defaults. Field names and strings are case-sensitive.
**Contains string** matches a whole array element. Boolean `true`
differs from the string `"true"`.

**Discovery headers** and **Supplementary headers** are saved and
exported as public settings. Keep credentials out of both tables.

### Write a JSON configuration

ExampleAI is a fictional provider that offers OpenAI models. Its
configuration uses the same settings as Freeplane's OpenAI preset,
with ExampleAI's own service and model list addresses. Replace both
example URLs with your provider's URLs before use. Keep API keys
and UUIDs out of the JSON.

```json
{
  "name": "ExampleAI",
  "chatApiFormat": "openai",
  "serviceAddress": "https://api.example-ai.example/v1",
  "apiKeyRequired": true,
  "models": [],
  "modelDiscovery": {
    "url": "https://api.example-ai.example/v1/models",
    "capabilitySource": "openrouter",
    "modelIdPrefix": "openai/"
  }
}
```

Freeplane gets the model list from ExampleAI and checks capabilities
in the OpenRouter catalog. The `openai/` prefix applies only to that
lookup. Freeplane sends the original model ID to ExampleAI.

To share a configuration with your users, see [For AI providers](#for-ai-providers).

### Update an account from JSON

Select the account and click **Update from JSON…**. Paste a complete
object with `chatApiFormat` and `serviceAddress`. The update keeps the
account's name, UUID and saved model references.

- Omitting `apiKeyRequired` or `models` keeps the corresponding setting.
  Use `"models": []` to clear the list.
- **Omitting `modelDiscovery` removes all discovery settings.** Including
  it replaces the entire section.
- Answering **No** to **Delete the API key?** keeps the old address and
  key but applies the other changes.

### Manage saved accounts and selections

Clear **Show provider name in model selector** in AI Preferences to
hide account names in chat, prompts and profiles. Entries for the
same model can then look identical.

Saved choices identify the account by UUID. Deleting it makes those
choices unavailable, even if you reuse its name. For scripts, see
[Copy UUID](../scripting/Asking_AI_from_scripts.md#choose-a-provider-configuration).

### Upgrade or transfer settings

Upgrading in place preserves keys and saved model selections. Existing
Custom and Ollama accounts keep their optional key setting. Check mixed
model lists and Custom accounts after upgrading. Wildcards now apply
in mixed lists, and Custom uses the OpenRouter capability check by default.

In Preferences, **Save** exports provider settings and UUIDs without
keys. **Load** merges accounts by UUID and keeps other local accounts.
A matching account keeps its local key only if the provider identifier
and effective service and discovery addresses are unchanged. Older
exports lack UUIDs, so Freeplane skips their provider settings.

## For AI providers

You can publish a ready-to-copy JSON configuration alongside your
setup instructions. Your users can then [paste it into Freeplane](#paste-a-configuration-as-json)
and enter their own API key.

Follow the [provider configuration guide](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane_plugin_ai/provider-configuration.md)
and check your configuration against the [JSON Schema](https://github.com/freeplane/freeplane/blob/1.13.x/freeplane_plugin_ai/provider-configuration.schema.json).
In your editor or validator, use the [raw schema URL](https://raw.githubusercontent.com/freeplane/freeplane/1.13.x/freeplane_plugin_ai/provider-configuration.schema.json).
Freeplane rejects a `$schema` field in the pasted JSON.
