# Slack Recipe Bot (n8n)

An automated n8n workflow that listens for recipe requests in a Slack channel, generates a practical ingredient list using OpenAI (`gpt-4o-mini`), and posts the formatted reply back to the originating channel.

## Architecture & Flow

`Slack Trigger` → `Filter` → `Edit Fields` → `Basic LLM Chain` (`OpenAI Chat Model`) → `Slack (Send a message)`

1. **Slack Trigger:** Listens for `message.channels` events via Slack Event Subscriptions.
2. **Filter:** Drops bot messages (`bot_id` not empty) and blank text to prevent infinite loops.
3. **Edit Fields:** Extracts `recipe` (`{{ $json.text }}`) and `channel` (`{{ $json.channel }}`).
4. **Basic LLM Chain:** Sends the recipe prompt to `gpt-4o-mini` and returns ingredients with approximate quantities.
5. **Send a message:** Posts the generated list back to `{{ $('Edit Fields').item.json.channel }}` using **Simple Text Message** mode.

## Setup Checklist

1. **Slack App Configuration:**
   - Enable **Event Subscriptions** with your n8n Webhook URL and subscribe to the `message.channels` bot event (`channels:history`).
   - Add `chat:write` under **OAuth & Permissions**, reinstall the app to your workspace, and copy the Bot User OAuth Token (`xoxb-...`).
   - Invite the bot to your target channel (e.g., `/invite @n8n Automation Bot`).
2. **n8n Credentials & Nodes:**
   - Connect your Slack Bot credential and OpenAI API credential.
   - Set **Send a message** → **Channel** to **By ID** with `{{ $('Edit Fields').item.json.channel }}`, **Message Type** to **Simple Text Message**, and **Message Text** to `{{ $json.text }}`.
   - Use the **Test URL** (`/webhook-test/...`) while unpublished for manual runs, then switch to the **Production URL** (`/webhook/...`), update Slack's Request URL, and publish/activate the workflow.

## Repository Contents

- `slack-recipe-bot-workflow.json` — Exported n8n workflow definition
- `README.md` — Project overview and setup notes