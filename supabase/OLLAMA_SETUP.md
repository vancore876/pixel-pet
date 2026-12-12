# Jeffery AI setup

Jeffery's parts assistant calls Ollama from the authenticated `jeffery-api` Edge Function. The browser never receives the Ollama key. Each research request searches Jeffery's imported `parts_catalog` rows and Ollama web search, then asks the model to compare that evidence. The assistant is read-only and does not modify notes, orders, or stock.

## Add the server secret

The API key was pasted into a chat. Revoke that key in your Ollama account and create a replacement before enabling the assistant.

In the Supabase Dashboard for project `tsidowtkxvozeczwhadz`:

1. Open **Edge Functions → Secrets**.
2. Add `JEFFERY_OLLAMA_API_KEY` with the replacement key as its value. The deployed function also accepts the existing secret named `JEFFERY` as a compatibility fallback.
3. Optionally add `OLLAMA_MODEL` to select another model available to your Ollama account. If omitted, Jeffery uses `gpt-oss:120b`.
4. Save the secrets. Supabase makes new Edge Function secrets available to deployed functions immediately; no redeploy is needed.

Never add the key to website JavaScript, Git, or a Netlify environment variable. It belongs in Supabase Edge Function secrets because the Jeffery API function performs the Ollama calls server-side. Jeffery prefers the dedicated `JEFFERY_OLLAMA_API_KEY` name. It also accepts `JEFFERY` for a team that already saved the key under that name; use that name only if its value is the Ollama key.

## Accuracy notes

The catalog cross-reference uses rows imported to Supabase under the `parts_catalog` collection. Web snippets are supplementary evidence. Jeffery labels catalog rows as candidates and asks for vehicle details when fitment is uncertain; confirm a fitment by VIN or a trusted manufacturer catalog before ordering.
