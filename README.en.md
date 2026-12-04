# ProjectHiro Help

[中文](README.md)

> This is a temporary short guide. More details will be added later.

## First-time setup

The app does not come with a model account or an API key. You need your own.

1. Sign up with a model provider that offers an OpenAI-compatible API, and create an API key.
2. In the setup wizard, enter:
   - **API address**: the provider's OpenAI-compatible address. A base address ending in `/v1` is enough.
   - **API key**.
   - **Model ID**: the model ID given by the provider.
3. Check the connection. This sends a few very short test messages and may cost a small amount. You can also skip the check and save directly.

To change these later, go to Settings › Model and connection.

## Helper model

On every turn, the app also asks a helper model to judge emotions and organize the conversation and memories in a fixed format. The helper model must support strict JSON Schema and allow reasoning to be turned off. Otherwise emotions and memories will often fail to compute, and replies will be slower. If left empty, the chat model is used.

Tested models:

- `openai/gpt-6-luna` (OpenRouter)
- `qwen3.8-flash`

## Cloud sync (optional)

Turn it on in Settings › Data sync. Memories and conversations are encrypted and uploaded to your own Cloudflare R2 or S3-compatible storage. API keys are not synced.

- You need: endpoint, bucket name, Access Key, Secret Key and a sync passphrase.
- Use the same sync passphrase and vault name on every device.
- The passphrase must be at least 12 characters. **If you lose it, it cannot be recovered, and the data in the cloud can never be decrypted.**

## Operations & slash commands (0.5.0-beta.2+)

Starting from `0.5.0-beta.2`, all slash commands have been removed. Messages starting with `/` are sent to her as normal chat.

All operations are now in the UI:

- **Data sync**: go to Settings › Data sync
- **Export data archive & clear memories**: go to Settings › Local data
- **Model & connection settings**: go to Settings › Model and connection
- **Quit the app**: open More › Quit in the chat view

## Cost and privacy

The app itself is free. When you chat, your messages and the related conversation history and memories are sent to the model service you set up, and the provider charges you. Conversations, memories and settings are stored on your device and are not uploaded to the developer.

## Having problems?

The code in parentheses at the end of an error message is the failure code. When you report a problem, include the version, your system, the steps that led to the error and the failure code. Contact details are on the About and help page in the app.

Do not include your API key, `.env` file or private conversations.
