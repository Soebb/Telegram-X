# Forward preview

## Experimental composer implementation
- Single destination, non-secret chats, no accompanying comment: open destination and stage the forward in the chat composer instead of immediately forwarding.
- The reply bar shows the selected message; tap it to open forward options. The send button confirms and the close button cancels.
- For copyable selections, the options allow toggling send-as-copy (hide original sender), removing captions, and editing one shared caption per album in the input. Standalone media retain their own caption. The first nonempty album caption is used as the editable caption, or the first item if none exists. Editing clears the other captions in that album; edited captions require sending as copies without original author attribution.
- Edited media are sent as copies grouped by album ID. Unchanged captions use native TDLib forwarding. Mixed selections containing unsupported content cannot be sent as edited copies.
- Existing input text is saved and restored when the preview ends. Caption editing is not enabled when attachments are already present.
- Multi-destination, comment and secret-chat routes remain unchanged.

## Telegram-X compatibility
- Use the existing executeSendMessageFunctions pipeline for sending; no dependency on TopicsGram-X sendQueue or forum restriction helper.
- Forward preview now registers pending messages with the chat manager during sending, following the normal send path, to reduce duplicate local display from send results and update events. Clear tracking after completion. This is a proposed fix pending device verification; album grouping and caption logic are unchanged.
- Existing basic send permission and per-message restriction checks remain in place.

## Verification still required
- Build and test on Android before merging. Check that editing and sending an album shows each item once immediately and after reopening the chat.
- Test album caption selection, formatting, grouping, copy attribution, cancellation and draft restoration.
- Test protected content, permission changes, topic changes, scheduling and recoverable errors.

