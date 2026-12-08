---
description: >
  Use only when the user explicitly asks for Qualia, or asks to profile a
  recipient's communication style (recipient profiling) before writing to
  them. Examples: "use Qualia to adapt this for Dana", "profile how Sam
  writes", "run recipient profiling on this thread". Do not use for ordinary
  writing requests that don't mention Qualia or recipient profiling, even if
  they name a person.
---

# Qualia — Recipient Intelligence

Qualia's MCP server has four tools: `qualia_profile_person`,
`qualia_adapt_message`, `qualia_analyze_message` and `qualia_draft_reply`.
Each works only with the text the user provides. Qualia does not look
anyone up anywhere else.

## Before the first call: tell the user what will be sent

Before the first Qualia tool call in a conversation, tell the user which text
you are about to send to Qualia and whose writing it is. For example: "I'll
send these two emails from Dana to Qualia to build her profile." Send only
text the user has shared for this purpose, and wait for the user to confirm
if they haven't already asked you to go ahead. If the user wants something
left out, remove it before sending.

## Which tool to use

- **Profile someone** (`qualia_profile_person`): pass a sample of that
  person's own writing as `sample_text`, and their email address as `email`
  if the user gives it. Returns a `person_id` and guidance on how they
  communicate. Qualia stores the derived profile (not the sample) under the
  user's account.
- **Adapt a draft** (`qualia_adapt_message`): pass the user's draft as
  `message`, plus the `person_id` from a profile as `recipient_id`. Returns
  the adapted draft.
- **Understand an incoming message** (`qualia_analyze_message`): pass the
  message as `message`. Returns its intent and whether it needs a reply.
  Stores nothing about the message.
- **Plan a reply** (`qualia_draft_reply`): pass the message being answered
  as `message`, and the sender's email as `recipient_email` if known. Returns
  a reply plan, and an adapted draft if you pass the user's rough reply as
  `your_draft`. This profiles the sender, so it stores a derived profile for
  them.

Profiling before adapting gives better results, but it isn't required: if the
user only wants a quick adaptation and has no sample, call
`qualia_adapt_message` without a `recipient_id` and say the result is
general rather than tailored.

## No writing sample

If there is no writing sample from the person (for example, a cold contact),
don't call `qualia_profile_person`. Tell the user that Qualia needs some of
the person's own writing to profile them.

## Writing the result

- Keep the final message in the user's own voice. Ask for a sample of the
  user's writing if voice matters to them.
- Describe a profile in plain language, such as "she prefers the decision
  first, then the reasoning", not in framework terms or labels.

## Data and deletion

Qualia keeps derived profiles for 90 days after the last request for that
person, under the user's account only. Writing samples, drafts and messages
are not stored. To delete a profile, the user can email hello@qualiaai.co.
Details: https://www.qualiaai.co/privacy-policy

## Sign-in

The first tool call asks the user to sign in to qualiaai.co. A Qualia account
is required.
