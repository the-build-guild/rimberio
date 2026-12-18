# Changelog

## Unreleased

## 0.3.7

Maintenance release with stability and security improvements. The n8n package remains at
0.1.13. Existing installations can update the image without new Compose volumes or services.
Keep the server connected to the internet while it first starts on the new version.

## 0.3.6

Application release; the n8n package remains at 0.1.13. Existing installations can update
the image without new Compose volumes or services. Review custom reverse-proxy limits
before uploading large files; image updates do not replace proxy configurations.

- Stream chat attachments through a binary upload endpoint. Support documents up to 2 GB
  without base64 copies across the server and browser worker. Preserve native media/HD mode,
  queue spacing, bounded temporary storage and retryable failures. Clean successful and expired
  uploads; retain the existing JSON API for compatibility.
- Update reverse-proxy examples for 2 GB binary uploads, long upload times and request
  streaming. Document temporary storage requirements and the 24-hour pending-file expiry;
  existing custom proxy configurations need the corresponding changes.
- Keep build-only patch sources and verification tooling out of published image layers.
- Update the ZIP dependency to fix a path-traversal advisory; keep dependency audit gates enabled.

- Accept 64 MiB file uploads with base64 overhead by raising the default encoded request
  limit to 128 MiB (configurable with API_BODY_LIMIT). Return an actionable 413 message.
  Preserve Document mode when sending files, including image/video MIME types.

- Add opt-in automatic imports from an existing WhatsApp Business label. Membership is
  managed by WhatsApp while enabled; failures retain the last known members. Existing lists
  stay manual by default. Imports do not change WhatsApp labels or send messages/read receipts.
- Render product messages as readable cards using their carried details and thumbnail.
  Keep opaque seller ids and encoded thumbnails out of displayed phone numbers/message text;
  check current price and availability with the seller rather than inferring monetary units.

- Publish channel photo/video updates with a bounded preview and optional caption. Keep
  failed attachments for review without automatic retries. Open received channel media on
  demand, and keep caption/Publish visible in phone and tablet layouts.
- Keep native channel file pickers stable during background redraws and skip file-input
  values during shared form restoration.

- Merge phone/LID duplicates in custom-list member selection, Contacts and Send contacts.
  Never show opaque WhatsApp identifiers as phone numbers. Improve member search, filter
  spacing, avatar sizes and checkbox targets; retain unavailable existing members safely.
- Add channel text publishing, name/description editing and notification muting. Publishing
  uses existing rate limits; failed writes preserve drafts without automatic replay. Channel
  roles control available actions. Selected updates can have their text copied.

- Recover after sleep/hibernation and network outages through one shared connection check
  and bounded retry backoff. Preserve the open conversation and unsent drafts, revalidate the
  operator session, and reconnect live updates. Failed sends are not replayed. Genuine session
  expiry opens sign-in once; stale pre-wake failures do not discard a newly verified session.
- Keep attachment previews inside the visible viewport. Phones use a bottom sheet; larger
  screens use a centered dialog. Toolbars wrap and image sizing adapts to tablet rotation and
  the viewport remaining above an onscreen keyboard.

- Create WhatsApp channels from an explicitly chosen account, with a name, description and
  optional JPEG/PNG/WebP icon. Account eligibility is enforced by WhatsApp; creation requires
  an administrator and is not retried automatically after an uncertain response.
- Open order messages to inspect items, quantities and WhatsApp's supplied monetary strings.
  Order details are read-only; this does not add checkout, payments or order processing.

- Keep the selected custom list visible as a named filter chip with a scoped search prompt.
  Fix oversized icons and vertical list names in the list manager, including its Sessions entry.
- Use WhatsApp profile names when an operator alias is absent; session views expose
  `profileName` separately from `friendlyName`. Remove duplicate Messaging links from Sessions.
- Business accounts can open and copy their published catalogue link. Product creation,
  editing and inventory management still take place in WhatsApp Business.

- Align voice-message playback controls and time labels; use thinner waveform bars.
- Keep React and Forward message shortcuts inside narrow conversations and make focused
  shortcuts visible to keyboard users.
- Move custom lists into the main chat filter menu with named New list and Manage lists actions.
  Contacts keeps Saved/Not saved filters together, with Business/Blocked in More filters.
  Account selectors show readable names and numbers without repeating numeric account names;
  keyboard selection stays in the dropdown. The Accounts shortcut uses a person-and-phone icon.

- Add **Read without sending read receipts** under Settings → Chats (off by default).
  Reading clears Rimberio's unread badges locally without sending a WhatsApp receipt.
  Local progress survives reopening the app; new messages in closed chats become unread.
  Replying or choosing Send WhatsApp read receipt marks the conversation read in WhatsApp.
  The preference covers every account in this browser; other linked devices can still send receipts.
- Shared Settings no longer shows one linked account's profile. A single Accounts shortcut
  opens Sessions; WhatsApp profile and privacy settings remain under each account.
  The inbox account picker shows names, numbers, selection and unread badges.
- Contacts adds Saved and Not saved filters based on WhatsApp's saved-contact flag, plus an
  explicit account selector. A public display name does not imply a saved contact.
  Contact listing no longer waits for every Business profile to load, and a malformed contact
  is reported as skipped instead of failing the whole address book.
- History adds account/period controls, outgoing-send totals, connection sample summaries,
  a daily table and CSV export. Loading failures are shown as errors, not empty history.
- Custom lists support naming, people/group selection, editing members and filters in the main inbox filter menu.
  Existing lists are retained. Lists can connect to existing WhatsApp Business labels:
  import label members into Rimberio, or explicitly apply saved members to WhatsApp while
  preserving other labels. Create new Business labels in WhatsApp Business first. Deleting a
  Rimberio list does not delete chats or its connected WhatsApp label.
- Keep message actions inside the conversation pane, including short incoming messages.
  Menus and pickers stay within the available screen space after scrolling or resizing;
  long menus scroll so every action remains accessible on small screens.
- Expanding reactions and using picker controls no longer closes the popover when its
  contents redraw.

## 0.3.5

- Forward a media message with an edited or cleared caption, or choose **Send as a new
  message** to send a text/media copy without the Forwarded label. Copies preserve document,
  voice-note and sticker delivery. Unchanged captions still use a real forward. All copies
  continue through the outbound rate limiter, including queued responses.
- The forward picker finds existing chats from formatted international or local phone
  numbers, and checks a number without an existing chat before offering it as a recipient.
- **Edit** is offered only after WhatsApp confirms the message can be edited. The edit card
  previews the text, Enter saves and Shift+Enter adds a line. The API returns HTTP 409 when
  WhatsApp refuses an edit, and adds `GET /v1/whatsapp/sessions/{id}/messages/{messageId}/editable`.
- Forward requests accept optional `caption` (up to 4096 characters) and `asNew` (boolean).
  Existing requests containing only `chatId` retain their forwarding behavior.
- Documents download only after a click, with progress and cancellation, and can be saved
  again from the browser cache. Explicit downloads request the original file, not a thumbnail.
- The photo viewer supports wheel and pinch zoom, dragging and double-click zoom. The photo
  editor adds pencil colors and thicknesses, with working undo and redo.
- Selecting messages keeps the conversation's scroll position. Quoted replies find their
  original message in groups. Just-sent messages remain visible while history catches up.
- WhatsApp system notices do not trigger incoming-message webhooks or auto-replies. Status
  updates and channel posts do not trigger auto-replies.
- Updated vulnerable matching, WebSocket and build-tool dependencies. Browser regressions
  now run as part of the launch gate; the dependency gate checks exact reviewed advisory IDs
  and rejects incomplete audit responses.
- Docker builds accept both official Alpine mirror URL layouts and resume interrupted
  runtime-package downloads from a cache per architecture, retaining signed package verification.

## 0.3.4

- Forwarding a message failed with "Internal server error" (console and
  `POST …/messages/{messageId}/forward`). WhatsApp Web now loads its forwarding code only when
  its own forward screen opens; Rimberio loads it before forwarding.
- Console: forwarding works as in WhatsApp. **Forward** in a message's menu (or **Select
  messages** in the chat menu) shows a checkbox beside every message and an "N selected" bar;
  its forward button opens a chat picker over the conversation with search, checkboxes, a
  preview of what is being forwarded and an optional message to send with it. The shortcut
  beside a photo or video opens the picker directly.
- Console: a message deleted for everyone stays in the conversation as "You deleted this
  message" or "This message was deleted", with WhatsApp's icon, in italics and without ticks,
  and the chat list shows the same. Deleting your own message for everyone used to remove it
  from the open conversation while the chat list still showed the deletion.
- A contact's message that they delete for everyone stays readable under "This message was
  deleted": its text and its full photo, video, voice message or document, when Rimberio received
  the message before the deletion (the file is fetched from WhatsApp at the moment of deletion and
  kept next to the session data). Delete for me removes it, including the kept file. In the API such
  messages carry `revokedOriginal`, and the media endpoint serves the kept file.
- Photos no longer appear blurred: before WhatsApp Web has a full photo, its low-resolution preview
  was sometimes delivered as the photo. Downloaded photos, videos, voice messages and documents are
  also kept in the browser (up to 400 MB), so they show at full quality straight after a reload;
  photos still loading show a spinner.
- Console: the message box is WhatsApp's single rounded bar with **+** (attach), emoji, the text
  and the mic/send button. Right-to-left text (Urdu, Arabic) is typed right-aligned, and the send
  button no longer turns back into the mic when a menu opens while text is typed.
- Console: the emoji picker follows WhatsApp's layout: category tabs on top, search, and sections
  (Smileys & people, Animals & nature, Food & drink, Activity, Travel & places, Objects, Symbols,
  Flags). It no longer shows horizontal scroll bars.
- Console: pressing the mic on a plain-HTTP address explains that browsers allow the microphone
  only on HTTPS pages, and how to allow it, instead of "not supported by this browser".
- Each linked number's own WhatsApp settings, under **Sessions ▸ number ▸ WhatsApp account**:
  **Profile** (change or remove the profile photo, edit the name and About, see the number),
  **Privacy** (last seen and online, profile photo, About, read receipts, groups, blocked contacts
  with Unblock; "My contacts except…" opens WhatsApp's contact picker to choose who is excluded)
  and, for a business account, **Business profile** (edit the description, address,
  business hours, email and websites; the category is shown). This replaces the session's old
  name/About/photo-URL dialog. They open at once with what is already loaded and refresh in the
  background. The Settings header opens the selected account's profile.
- Settings ▸ **Chats** (Enter is send, spell check, replace text with emoji, such as :) with 🙂)
  and **Help and feedback**. The theme stays under Appearance.
- New API: `GET …/sessions/{id}/me`, `DELETE …/profile-picture`, `GET` and `PUT …/privacy`,
  `GET` and `PUT …/privacy/except/{setting}`, `PUT …/business-profile`. `GET …/me` answers from WhatsApp Web's own copy instead of asking
  WhatsApp's servers, which took up to several seconds.
- Reading a contact's About and changing your own About failed with the current WhatsApp Web (it
  moved About to a new "text status"); both work again.
- The linked accounts show as online while the console is open in front, and offline shortly after
  it is hidden or closed, as WhatsApp Web does (Settings ▸ Privacy ▸ "Show me online while Rimberio
  is open"). Who can see it follows the account's "Last seen and online" privacy.
- Console: in-chat search showed garbled characters instead of "Searching…".
- Console: dropdowns (Audit Log filters, proxy type, business hours and others) use the console's
  own style, and their open list is drawn in the console's menu colours in Chrome and Edge instead
  of the system's grey list.
- Console: a message you send no longer shows twice for a moment.
- Console: delivery ticks use WhatsApp's own clock, single, double and blue icons. Messages typed
  in the console are no longer held for the 2–5 s send spacing, so the single tick appears at
  once; the per-minute and daily send limits still apply, and API sends are paced as before.
- Chats: pin more than three chats. WhatsApp allows three pins, which stay in WhatsApp and on the
  phone; further pins are kept by Rimberio (`pinnedLocally` in the chat list), and unpinning a
  WhatsApp pin moves the longest-held Rimberio pin into the free slot.
- Console: Settings ▸ Sessions ▸ Webhook shows the saved webhook (URL, events, enabled). It
  always showed an empty form, so saving it again could replace the configuration by mistake.
  The signing secret is never shown in full; the form says when one is saved and that saving
  with the secret field blank removes it.
- API reference (`/api-docs`) redesigned: a header with links to the console, the OpenAPI file and
  the guides; a quick-start and conventions overview; endpoint groups under five sections
  (WhatsApp, Inbox and automation, Events and integrations, Session settings, Administration),
  each described; copy buttons for the base URL and for every endpoint's full URL; and light and
  dark themes that follow the console's theme setting. The sections are published in
  `openapi.json` as `x-tagGroups`, and the endpoint list (`endpoints.md`) follows them.
- API reference: the server list shows the address requests actually go to (for example
  `https://wa.example.com`) instead of "/". The published `openapi.json` declares the server as
  a `baseUrl` variable, which API clients such as Postman ask for, and now includes the same
  introduction and endpoint group descriptions.
- Console: Copy buttons did nothing when the console was opened over plain HTTP (for example on a
  LAN address): new API keys, group invite links, license activation links, message text and
  copy-code buttons. They copy now, and a new API key has a copy icon next to it.
- Console: the settings drawer ends with the version (for example `v0.3.4`) and the update state
  ("Up to date", "Update available: …", "Development build") instead of a tagline.
- Console: buttons under business messages (links, calls, copy code, lists) are separated from the
  message by a divider line, as in WhatsApp; the line was missing, so the buttons ran into the
  message. Hovering a button no longer shows a highlight (it overlapped the bubble's edge) or
  underlines link buttons. The download button on document cards gets its intended outline.
- Documentation: README and Docker Hub screenshots of the console, the account switcher, linked
  numbers, a number's privacy settings and business profile, webhooks, API keys, auto-reply rules
  and the API reference (demo data only).
- n8n publishing workflow supports npm trusted publishing (no stored npm token).

## 0.3.3

- n8n 0.1.13: the credential's documentation link and the plugin README point to the public API
  guide; they led to a page that does not exist.
- Show buttons and lists in business messages (chatbots, WhatsApp Business API, delivery and
  bank notifications) the way WhatsApp does, and answer them: pressing a reply button sends a
  real button reply, and a list opens a dialog to pick and send an option. Link, call and
  copy-code buttons work too. List messages previously appeared as empty bubbles, and buttons were
  missing entirely. Photo headers on these messages now load in full instead of as a preview.
- API: messages carry a new `interactive` field (header, footer, buttons, list) in chat history,
  search, the `message` webhook and the live event stream. `body` now holds the text of list
  and call-to-action messages, which was empty. New
  `POST /v1/whatsapp/sessions/{id}/messages/{messageId}/interactive-reply` presses a reply button
  (`buttonId`) or chooses a list option (`rowId`).
- Fix every message being reported as forwarded in the `message` webhook (`forwarded`), the
  Cloud API compatible webhook and message history (`isForwarded`).
- Console, compared side by side with WhatsApp Web:
  - Group members who are not in your contacts show as "~ profile name" with their phone number,
    instead of a long internal number; the same in the chat list.
  - "Forwarded" label on forwarded messages.
  - Urdu, Arabic and other right-to-left text is right-aligned, as in WhatsApp.
  - Documents show as a file card with name, page count, type and size.
  - Lines starting with "* " or "- " show as bullet points.
  - Groups where only admins can post show "Only admins can send messages" instead of a message
    box.
  - The chat stays at the newest message while photos and videos load in.
  - Chat names follow WhatsApp's own rules: the chat list names a business only when WhatsApp
    does (blue-tick businesses), and the chat header shows a verified business's name (for
    example "TCS Private Limited") even when the list shows its number.
  - Group events in the conversation: "~Ali added +92…", "You removed …", "… left", admin
    changes, group name and settings changes, and disappearing-message changes.
  - The group header lists the members (saved contacts, then profile names, then numbers, then
    "You"), as WhatsApp does.
  - Web links in messages open in a new tab, and phone numbers in messages open a new chat with
    that number (after checking it is on WhatsApp).
  - Messages longer than 768 characters are shortened with "Read more", cut at the same place
    as in WhatsApp.
  - Phone numbers are written the way WhatsApp writes them ("+92 300 1234567",
    "+1 (555) 123-4567") throughout the console. Contact search still matches typed digits.
  - The chat list, desktop notifications, search results and the reply bar show message text
    without formatting markers ("Payment Safety Alert!", not "*Payment Safety Alert!*"). Reply
    quotes show the quoted text formatted, its first paragraph only, as WhatsApp does.
  - Links show WhatsApp's preview card: the image, title, description and site.
  - New chat: typing a phone number in the search box checks it is on WhatsApp and offers it to
    chat with, as the dial pad does; contacts are also found by their number's digits.
  - Typography matches WhatsApp Web (same font, message text 14px on 20px lines, 16px chat
    header, 22px message box line).
  - The settings drawer ends with a compact version line (name, version, update state) instead
    of the large logo; it opens Settings ▸ Updates.
  - Status updates and channel posts no longer appear as conversations (or inside the poster's
    chat) when they arrive, and no longer raise message notifications.
  - Clicking a photo that has not loaded downloads it in place, as in WhatsApp; clicking the
    loaded photo opens the viewer.
  - Contact info follows WhatsApp's panel: business name, number, category and opening hours
    at the top; the business profile (description with Read more, hours, address, website,
    email); media, links and docs with the latest photos; starred messages, mute,
    disappearing messages and encryption; about and phone number; groups in common; add to
    favourites, add to list, clear, block and delete. More compact, on one surface.
  - Hover highlights are inset rounded rectangles throughout (contact info, new chat, starred
    messages, search results, menus, list dialog, settings profile, diagnostics).
  - The side rail uses WhatsApp-style glyphs in WhatsApp's order and sizes (Chats filled when
    open, Calls, Status, Channels, Groups), then a divider and this console's own tools.
  - Captions under photos have normal padding; portrait videos no longer leave an empty strip.
  - Right after a server restart, opening a chat shows its recent messages instead of only the
    last one.
- API: `GET /v1/whatsapp/sessions/{id}/contacts/{contactId}` adds `business` (profile),
  `chat` (media, link and document counts, disappearing-messages timer) and `recentMedia`.
  `country` is now taken from the real phone number (it could name the wrong country for a
  contact addressed by LID). The `message_live` event no longer carries status updates or
  channel posts; the `message` webhook is unchanged.
- API: chat history messages carry `linkPreview` (url, title, description, small image), and
  `GET /v1/whatsapp/sessions/{id}/messages/{messageId}/link-preview-image` returns the large
  preview image.
- Console: the update notice in Settings opens Settings ▸ Updates, and the Updates entry is
  marked "New" while a release is waiting. The console re-reads the update status every hour.
- Settings ▸ Updates says when the server runs a development build, which is not compared with
  releases, instead of "Up to date".

## 0.3.2

- Fix linking new numbers (and re-linking logged-out ones): WhatsApp now serves a separate
  login page that previously failed with "Cannot read properties of null (reading 'Socket')".
  The QR code and pairing code are shown from that page again.
- Fix photo, video and document sends that WhatsApp rejected while the API and console reported
  them as sent. Real send failures are now returned as errors.
- Console: send several attachments at once. Paste more images into an open preview, pick
  multiple files, give each file its own caption, and remove files before sending.
- Console: paste videos and documents copied in the file manager (previously only images), and
  drag files onto a chat or into the open preview to send them.
- Console: the message box returns to one line after sending, and the chat scrolls to the
  message just sent.
- Update notices: the console shows when a newer release is available, with its release notes
  (daily check of the public release list; nothing about the install is sent;
  `DISABLE_UPDATE_CHECK=true` turns it off). New `GET /v1/updates` and `POST /v1/updates/check`.
- One-click updates on servers set up with `install.sh`: Settings ▸ Updates installs the newest
  release, backing up the database and linked-number logins first and rolling back automatically
  if the new version does not start (`POST /v1/updates/install`). Existing installs enable it by
  running `install.sh` again.

## 0.3.1

- Move public guides, installer and plugin source to the-build-guild/rimberio.
- Update API reference links and n8n package repository metadata (0.1.12).

## 0.3.0

- Fast conversation summaries, cached recent messages and cursor-based older history.
- Live message deletion reconciliation and filtering of contact-only notification shells.
- Browser-compatible video conversion, video posters and real voice-note waveforms.
- Responsive operator UI, media viewer and improved settings navigation.
- Persisted API documentation switch and revised Swagger reference.
- Automated VPS installation with HTTPS and cloud-init templates.
- n8n 0.1.11: conversation pagination, history cursors and full media downloads.



Image tags follow the version numbers below. The compose file pins an exact tag on purpose —
upgrading is a deliberate one-line edit, not something that happens on the next `pull`.

## 0.1.0

First public release.

**Core**
- Link one or more WhatsApp numbers by QR code or pairing code
- REST API — 103 endpoints, Swagger UI at `/api-docs` when enabled
- Operator console modelled on WhatsApp Web: chats, calls, contacts, groups
- Webhooks and server-sent events for `message`, `message_sent`, `status`, `call`

**Messaging** — text, media, location, polls, stickers; reply, react, edit, delete, star,
forward, pin; message search and media download.

**Chats and contacts** — history, archive/pin/mute/mark-read, pinned messages, contact detail
with about text and groups in common, block/unblock, WhatsApp Business labels.

**Groups** — create, participants, admins, invite links, subject and description.

**Safety**
- Per-session rate limiting: burst cap, daily cap, randomised spacing between sends
- Deferred sends are queued and answered `202`, not dropped
- Ban-risk warnings in the console
- Audit log of every mutating request
- `check-number` to confirm a number is on WhatsApp before messaging it

**Automation** — keyword and regex auto-reply rules with business hours and cooldowns;
one-click templates; an [n8n community node](examples/n8n.md) with a self-registering trigger.

**Platforms** — images published for linux/amd64, linux/arm64, and linux/arm/v7 (Raspberry Pi 4/5 on 64-bit OS, and 32-bit installs or older Pi 2/3, respectively).

**Operations** — watchdog with automatic recovery from crashed browsers, uptime and
message-volume history, Prometheus metrics, JSON logging, session backup/restore,
config export/import, scoped API keys.

### Known limitations

- **One webhook configuration per session.** Two consumers pointed at the same session will
  overwrite each other.
- **Reads are live.** Nothing is mirrored into the database, so large history reads are slow
  and cost a round trip into a real browser.
- **Roughly 1 GB of RAM per linked number.** Each one is a real Chromium process.
