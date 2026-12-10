---
name: draft-group-message-in-nimble
description: Prepare a Nimble group message, one email sent to each recipient separately, as a draft for the user to review and send in Nimble, and change such a draft. Use for newsletters, announcements, and outreach to chosen contacts, a tag or saved search, or a Nimble email list. The assistant cannot send or schedule group messages; it can delete a draft when the user asks.
---

# Draft a group message in Nimble

Use the Nimble MCP connector as the source of truth. The tools only save drafts: nothing is sent until the user opens
the draft in Nimble and sends or schedules it there. Never say a message was sent or scheduled.

## Create a draft

1. Find the recipients. A draft takes contacts, email lists, or both:
   - For a small list, get contact IDs with `search_contacts` and pass `contact_ids`.
   - For a group described by a filter, such as a tag, owner, or "not contacted in 60 days", build the query as
     `find-contacts-in-nimble` describes and pass it as `contact_query`; it takes up to 5000 contacts. Check the query
     with `search_contacts` first when the user did not name the exact contacts, and prefer a tag to a long list of
     values.
   - For a saved search (a segment), find it by name with `list_contact_saved_searches`, check its `query` with
     `search_contacts`, and pass that query as `contact_query`.
   - For an email list, find it by name with `list_email_lists` and pass its `list_id` in `email_list_ids`.

   Contacts from `contact_ids` or `contact_query` are copied into the draft when it is saved, so later changes to a
   tag or a saved search do not change the draft. An email list stays linked: its members at send time get the
   message, and when `opt_in_enabled` is true only those who confirmed. If the user says "list", check both
   `list_email_lists` and `list_contact_saved_searches`, and ask when the name matches one of each.
2. Write the content, or reuse a template. Call `list_message_templates` when the user names a template or asks for a
   designed email, and pass its `template_id`; a `subject` or `body` passed with it replaces the template's one, but a
   template made in the email builder is used as it is. Without a template, write a short `subject` and a `body` in
   simple HTML: `<p>`, `<br>`, links, lists, and bold or italic text.
3. Personalize with merge tags such as `*|FName|*` and `*|CompanyName|*`. Add an unsubscribe link,
   `<a href="*|Unsubscribe|*">Unsubscribe</a>`, to marketing emails; an `email_marketing` sender requires it. For any
   other tag, such as a custom contact field, take it from `list_merge_tags`; Nimble refuses unknown tags.
4. Leave `sender_credential_id` empty to send from the user's default mailbox. When the user names a sender, call
   `list_sending_mailboxes` and pass the `credential_id` of that mailbox. One address can be listed twice, as a
   `mailbox` and as `email_marketing`; ask the user which one to use unless they already said it. Opens and clicks are
   tracked unless the user asks otherwise. Leave `is_shared` empty unless the user says who should see the draft: a
   draft from a private template stays private, and other drafts are shared with the team.
5. Call `create_group_message_draft` once. If the response is unclear after a transport failure, look for the draft
   with `list_group_message_drafts` before creating it again.

## Report the result

Tell the user the subject, the sender, the email lists, and `recipients_count` as an estimate: an address that is
both a contact recipient and in an email list is counted twice, and Nimble sends to it once. Name the `cc` and `bcc`
addresses that a template added. List the contacts from `contacts_without_email`, which were left out because they
have no email address, and `not_found_contact_ids`, which do not exist or are not visible to the user. Pass on any
`warning`, for example that a query found more contacts than a draft takes, and `before_sending`, what the user must do
in Nimble before the draft can be sent. Say that the draft is saved in Nimble
Group Messages, ready to review and send.

## Change a draft

1. Find the draft with `list_group_message_drafts` and read it with `get_group_message_draft`. It shows the first 50
   recipients and the `email_lists`; `recipients_count` estimates the full number, including members of email lists.
2. Call `update_group_message_draft` with only the parts to change. `add_contact_ids` and `remove_contact_ids` change
   the current recipients, and `add_email_list_ids` and `remove_email_list_ids` change the email lists; `contact_ids`
   or `contact_query` replace all recipients and drop the email lists, so use those only when the user asks for a new
   recipient list. To keep only email lists, pass an empty `contact_ids` with `add_email_list_ids`. To change the
   sender, pick the mailbox with `list_sending_mailboxes` as when creating a draft. A private template applied to a
   shared draft needs `is_shared`: ask the user whether the team may see the template content. Only the creator of a
   draft can change it, and the body of a draft made in the email builder can be changed only in Nimble.

## Delete a draft

Call `delete_group_message_draft` only when the user asks to delete a draft. Name the draft by its subject, wait for an
explicit yes, and delete only the drafts the user confirmed. Only the creator of a draft can delete it.

Report permission or validation errors as they are; do not try another route.
