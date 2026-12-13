# Project memory

## Product intent & audience

- App for Arabic-speaking users: team/staff management for apartments/units — hosts (مضيف), cleaners (منظف) per owner, schedules, reports, admin dashboard, chat/messaging, voice calls, group chats.
- Calendar: iCal export, sync, email invitations via deployed Supabase edge functions.
- Chat is a core feature: direct conversations + groups, unread counts, badges, in-group reporting. Chat must be available on every role's page, including the cleaner (صفحة العامل) — top-bar messages button with unread badge and a floating chat window.

## Brand personality & voice

- UI language is Arabic; respond in Arabic.

## Visual design & UX direction

- React + Vite frontend; data layer is Supabase (DB, RLS, edge functions).
- Top nav: notification bell only — invitations merged into the bell as a unified popover (notifications + invitations tabs with inline accept/reject). Separate invitations button removed.
- Group screen: report button (file icon next to group name) sends daily report as text message (total units, per-unit status, occupancy rate, today's arrivals).
- Cleaner page now includes messages button + floating chat window (conversation list, unread badges, start DMs with team members).

## Decisions, constraints & rationale

- Mandatory unique username on signup (shown with @); legacy accounts derived from email (numeric suffix on duplicates). Profile username via DB column + profile-creation trigger.
- Invitations creatable/acceptable by username or email; RLS intentionally loosened so invitees see owner + invitation list; accept links to team, reject marks rejected.
- Keep code/migrations aligned with applied DB schema — a missing profile column once silently broke profiles and invitations.
- Chat architecture: exactly one shared ChatStateProvider at the App root — never nest a second one (e.g. around the Cleaner route). Duplicate providers created duplicate realtime channels and caused slowness; render chat UI outside a provider was also a crash source.
- Unread counter must reset immediately everywhere and increment in realtime without reload; avoid stale closures over `conversations`; message send must not block on post-save side effects.
- Group membership integrity: group creator and newly added members must be registered as members (DB auto-membership on add, backfilled legacy groups); read/send policies extended to include group creator — this fixed group send failures and new-worker message issues.
- A type-definition bug in the shared chat state crashed the Cleaner screen; fixed — keep shared-state types consistent.
- Voice calls use WebRTC with TURN (strict NAT); signaling tolerant of early ICE candidates; auto-reconnect on transient network loss.
- Git blocked in this environment; project imported via ZIP. Supabase edge functions deployed from workspace; type checking and production build verified passing.
- Credentials/secrets live in secure storage or Supabase config — never in repo or memory.

## Open questions & assumptions

- `.bolt/prompt` holds global design/tooling rules; not duplicated here.
- Exact business domain (short-term rental staffing?) not fully confirmed.
- Deployment target, hosting, and audience scale unknown.
- TURN provider/limits unknown (credentials in secure config).
- Users may need to log out/in once after DB policy changes to refresh connections — verify this guidance holds.