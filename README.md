# Qualia: Recipient Intelligence for Claude

Qualia helps Claude write to a specific person in the way that person prefers to read. You share a sample of someone's own writing, and Qualia returns a short profile of how they communicate: what to lead with, what to avoid, tone and length. Claude then uses that profile to adapt your draft or plan a reply.

The plugin connects Claude to Qualia's hosted MCP server at `https://api.qualiaai.co/mcp/sse` and includes one skill, `adapt`, that runs only when you ask for Qualia or for recipient profiling.

You need a Qualia account. The first time you use a tool, Claude asks you to sign in to qualiaai.co.

## Tools

The server exposes four tools. None of them looks anyone up anywhere else: each one works only with the text you give it.

### `qualia_profile_person`

- **Receives:** `sample_text` (required), meaning text written by the person you want to profile. `email` (optional), the person's email address, used to keep their profile under one stable ID.
- **Returns:** a `person_id`, a communication archetype, a communication strategy, writing guidance (what to lead with, what to avoid, tone, length), and a confidence score.
- **Stores:** the derived profile for that person, under your Qualia account. See [What Qualia stores](#what-qualia-stores). The writing sample itself is not stored.

### `qualia_adapt_message`

- **Receives:** `message` (required), the draft you want adapted. Optionally: `recipient_id` (a `person_id` from `qualia_profile_person`), or `recipient_context` (a writing sample from the recipient) with `recipient_email`, plus `channel` and `intent`.
- **Returns:** the adapted message, a confidence score, the recipient's archetype, and the strategy applied.
- **Stores:** your draft is not stored. If you pass `recipient_context`, Qualia first profiles the recipient exactly as `qualia_profile_person` does, and stores that derived profile.

### `qualia_analyze_message`

- **Receives:** `message` (required), an incoming message. `subject` (optional).
- **Returns:** the message's intent (for example, a request or a follow-up), whether it needs a reply, a confidence score, and a short explanation.
- **Stores:** nothing about the message or its sender. Only the usage record that every call creates (see below).

### `qualia_draft_reply`

- **Receives:** `message` (required), the message you are replying to. Optionally: `thread` (earlier messages), `recipient_email` (the address of the person you are replying to), `channel`, and `your_draft` (a rough reply to adapt).
- **Returns:** a reply plan: the sender's archetype and communication strategy, the message's intent, whether a reply is needed, and formatting guidance. If you include `your_draft`, it also returns that draft adapted to the recipient. Claude writes the final reply from this plan.
- **Stores:** this tool profiles the person who wrote `message`, so it stores a derived profile for them, just as `qualia_profile_person` does. Without `recipient_email`, that profile is filed under an anonymous ID derived from the text. The message, thread and draft are not stored.

## What Qualia stores

For each person profiled, Qualia keeps the following, scoped to the Qualia account that made the request:

- the email address you supplied, or an anonymous ID if you supplied none
- the derived profile: archetype, communication strategy, four style scores and a confidence score
- a history of those derived scores, one entry per profile request, with the word count of the sample and the model version

Each new profile request for the same person updates their stored profile. That history is how Qualia tracks a relationship over time. The plugin's tools do not return that history; it is available to developers through Qualia's REST API (`GET /api/v1/relationship/{person_id}`).

What Qualia does **not** store: writing samples, drafts, messages and threads. They are sent to the AI language model that produces the result, then discarded.

**Usage and security records:** every call also creates a usage record: your account, the tool or endpoint, the time, the credits used and, for profile requests, a one-way hash of the person ID and the word count. Security and deletion audit logs hold the same kind of one-way hash, never a name, email address or text. These records are kept for billing, security and proof of deletion.

**Who can see it:** only the Qualia account that created a profile can read it, through the API or these tools. Qualia staff access stored data only to operate the service, for support and security. Qualia does not sell this data, does not use it for advertising, and does not use it to train public AI models.

**How long:** a person's stored profile and score history are deleted 90 days after the last profile request for that person.

**How to delete a profile:** email hello@qualiaai.co with the email address or `person_id` of the profile and the Qualia account it belongs to. Developers can also delete a profile directly with `DELETE /api/v1/relationship/{person_id}`.

**If you were profiled and don't use Qualia:** email hello@qualiaai.co with your email address and we will delete any profile filed under it.

## Where profile data comes from

Only from what the user supplies in the request. The plugin's tools do not search the web, buy data, or look people up in any other source. A profile is only as good as the sample you provide.

Separately from this plugin, Qualia's REST API offers an optional Attio CRM integration. If a customer connects their own Attio workspace, Qualia can find and update that contact in the customer's Attio by email address. It is off unless the customer turns it on, and none of the four tools above use it. With no writing sample, Qualia has nothing to profile, and the skill tells you so instead of guessing.

## AI model processing

To produce a result, Qualia sends the text in your request to an AI language model: Qualia's default model provider, or your own model if you configure one through the REST API. Our [privacy policy](https://www.qualiaai.co/privacy-policy) describes this processing.

## The skill

The `adapt` skill runs only when you ask for Qualia, or for recipient profiling. Before its first profile call in a conversation, Claude tells you exactly which text it will send to Qualia, and only sends text you have shared for that purpose.

## Privacy policy

https://www.qualiaai.co/privacy-policy

## Support

hello@qualiaai.co · https://www.qualiaai.co/developers

## License

MIT
