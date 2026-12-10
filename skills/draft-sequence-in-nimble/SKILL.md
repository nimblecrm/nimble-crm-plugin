---
name: draft-sequence-in-nimble
description: Build a Nimble sequence, an automated series of emails, delays, and conditions that each contact goes through on their own, as an unpublished draft for the user to review and publish in Nimble, and change existing sequences the same way. Use for follow-up cadences, outreach, and nurture sequences. The assistant cannot publish, pause, or archive a sequence, or add contacts to it; it can delete a sequence that was never published.
---

# Draft a sequence in Nimble

Use the Nimble MCP connector as the source of truth. The tools only save unpublished drafts: nothing is sent and no
contact enters a sequence until the user publishes it and adds contacts in Nimble. Never say a sequence was published,
started, or sent.

## How a sequence works

A contact goes through the steps one by one, starting when the user adds the contact:

- `send_message` sends an email from the sequence mailbox. Merge tags such as `*|FName|*` and `*|CompanyName|*`
  personalize it; `list_merge_tags` lists all of them, and Nimble refuses unknown tags.
- `delay` waits a number of `days` or `hours` after the previous step. With `days`, `at` sets the time of day and
  `avoid_weekends` moves a wait that ends on Saturday or Sunday to Monday. Days are always calendar days: "3 business
  days" from Thursday ends on Monday with `days: 3, avoid_weekends: true`, not on Tuesday. When the user asks for
  business days, pick the closest wait and tell them. A delay cannot count from an event date, such as a webinar; pick
  the closest delay and tell the user.
- `condition` checks the contact and acts on the result. Its `tests` check what happened to the messages the sequence
  sent (`replied`, `opened`, `clicked`, or `bounced`, with `happened: false` for "did not") or whether the contact
  matches a contact search. Exactly one of `if_true` and `if_false` has `exit`, which ends the sequence for the contact
  as `successful` or `unsuccessful`; the other branch goes on to the next step. Either branch can also put the contact
  into another sequence with `enter_sequence_id`. With `wait_up_to`, the condition waits until the tests are true, up
  to that time, and only then runs the false branch. With `wait_up_to`, `happened: false` is allowed only as the only
  test, on the last message, and works the other way round: "no reply within 3 days" runs the false branch as soon as
  the contact replies, and the true branch after 3 days without a reply.
- A contact that goes through all steps completes the sequence with the outcome `completed_is_successful` sets.

Exit rules are checked for every contact all the time, not at one step: "stop as soon as they reply or click" is an
exit rule. Unsubscribed and bounced contacts always leave a sequence, so they need no rule.

A typical follow-up: an intro email, a 3-day wait, a condition "replied to the last message" with `wait_up_to` that
exits successfully when true, a follow-up email, and an exit rule for a reply to any message. Write each follow-up so
that it makes sense to someone who did not read the previous one. With `thread_mode`, every message is sent as a reply
in the thread of the first one, so all messages need the same subject.

## Create a sequence

1. Agree on the plan with the user when the request is vague: the number of emails, the waits between them, and when
   a contact should leave the sequence. Propose a plan instead of asking many questions.
2. Write each email: a short `subject` and a `body` in simple HTML, `<p>`, `<br>`, links, lists, and bold or italic
   text. Give every message step a unique `name`, such as "Intro" or "Follow-up 1". Add an unsubscribe link,
   `<a href="*|Unsubscribe|*">Unsubscribe</a>`, to marketing emails; an `email_marketing` sender requires it. A
   personal sales email usually goes without it.
3. Leave `sender_credential_id` empty to send from the default mailbox. When the user names a sender, call
   `list_sending_mailboxes` and pass the `credential_id` of that mailbox. Leave `is_shared` false unless the user wants
   the team to use the sequence. To put contacts into another sequence, find its `sequence_id` with `list_sequences`.
4. Call `create_sequence_draft` once. If the response is unclear after a transport failure, look for the sequence with
   `list_sequences` before creating it again.

## Report the result

Tell the user the sequence name, the sender, and the steps in order in plain words, such as "Day 0: Intro; wait 3
business days; if no reply, Follow-up". Say that the sequence is saved unpublished in Nimble Sequences, and that the
user reviews it, publishes it, and adds contacts there. If the response has `warnings`, tell the user each one in
plain words: a sequence that this one moves contacts into is not active yet, and contacts that reach that step fail.

## Change a sequence

1. Find the sequence with `list_sequences` and read it with `get_sequence`. It shows the steps and exit rules in the
   shape `update_sequence_draft` takes, and the sender and tracking of the messages.
2. Call `update_sequence_draft` with only the parts to change. With `steps` or `exit_rules`, pass the `updated` value
   from `get_sequence`; if the sequence changed in Nimble since then, read it again and repeat the change. `steps`
   replaces all steps, so list every step:
   - a step that stays as it is: `{"step_type": "keep", "step_id": ...}`;
   - a changed step: the step from `get_sequence` with its `step_id` and the new values;
   - a new step: without `step_id`.

   A step left out is deleted. Keep the `step_id` of every step that stays: Nimble tracks the progress of contacts and
   the message statistics by step, so a step with a new ID starts from nothing. A step with `editable` false, such as
   a workflow move, a created activity, or an email made in the email builder, can only be kept with `keep`. Exit
   rules work the same way: `exit_rules` replaces all of them, and `{"keep": "<name>"}` leaves one as it is.
3. `sender_credential_id`, `track_opens`, and `track_clicks` change every message step at once.

In a published sequence, step and rule changes go to an unpublished draft: contacts keep going through the published
steps until the user publishes the draft in Nimble. Tell the user this. The name and sharing change at once. Only its
creator can change a sequence, and a shared one also a user who may edit shared records. Report permission or
validation errors as they are; do not try another route.

## Delete a sequence

Call `delete_sequence_draft` only when the user asks to delete a sequence, for example a test sequence. Name the
sequence, wait for an explicit yes, and delete only the sequences the user confirmed. Only the creator can delete a
sequence, and only one that was never published; tell the user that a published one can be archived in Nimble.
