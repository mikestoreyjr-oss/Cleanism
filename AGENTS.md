<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

## Cleanism architecture rules
- Web app on TanStack Start (not React Native/Expo): the platform only supports web; keep layouts mobile-first so it can later be wrapped for app stores.
- All signed-in pages live under `src/routes/_authenticated/`; its `route.tsx` gates auth and sends un-onboarded users to `/onboarding`, so child routes need no auth code.
- Read data via query options in `src/data/queries.ts` and write via the browser client under RLS; only privileged work (account deletion, email verification proof) goes in `src/lib/account.functions.ts` server functions.
- Agenda/progress/streak/grocery/pricing logic stays pure in `src/lib/*` and is covered by `src/test/cleanism-rules.test.ts`; UI never re-implements it.
- Routine tasks are archived, never deleted, on edit so past completion history survives.
- Basic access uses authenticated sessions and owner RLS without email gates; automatic signup confirmation never creates inbox proof. Preserve existing proof, invalidate it on email change, and record new proof only from recent provider email-link sessions so purchases cannot bypass verification.
- Verification resends use provider-managed single-use tokens and server throttling plus a persistent 60-second UI cooldown; never build a parallel token system.
- Authentication emails use the managed scaffold handler and six React Email templates; preserve signature verification and automatic HTML/plain-text sending, with no application email queue.
- Plus access comes only from `subscriptions`, written by the signed payments webhook (`src/routes/api/public/payments/webhook.ts`); users can only read it. `entitlements` is deprecated.
- All Stripe calls go through `createStripeClient` in `src/lib/stripe.server.ts` inside `src/lib/payments.functions.ts` server functions, which re-check email verification and existing access server-side.
- Purchasable plan validation is separate from legacy subscription recognition: keep retired IDs readable for existing access, but reject them in checkout and plan-change inputs to prevent new sales.
- Wide screens use a left sidebar (`SideNav`); phones use the bottom tabs.
- Reminders are in-app (browser notification or toast) while the app is open, driven by `ReminderScheduler` re-reading the agenda, so edits cancel/move reminders automatically.
- Route guards and display-only user reads use `supabase.auth.getSession()` (local), not `getUser()` (network): it keeps navigation instant while RLS still enforces access.
- Root auth listener only refetches when the signed-in user id changes and clears the query cache on sign-out: Supabase re-emits SIGNED_IN on tab focus, and stale data must never leak between accounts.
- Long option lists (e.g. time zones) use a native `<select>`, not Radix Select, which renders every item on each render.
- Pastel surfaces use the `bg-pink|yellow|blue|sage|lavender` tokens with `text-ink`/`text-ink-muted` (fixed charcoal), and nav chrome uses `bg-chrome`: pastels stay light in both themes, so their text must not follow the theme foreground.
- Creating a task/routine/goal from anywhere goes through `QuickCreateProvider` (`useQuickCreate`) mounted in the authenticated shell, so the top-bar plus button and sidebar share one picker.
- Hygema streams through `src/routes/api/cleanbot.ts`; private cost config and transactional ledger reservations/settlement enforce rolling/cycle caps, preventing concurrent overspend and chat-deletion resets. Only server-checked admins can inspect usage.
- Cleanbot plans arrive as a `propose_plan` tool part and only become tasks when the user taps Add in `PlanCard`.
- The assistant UI uses browser speech recognition for draft-only dictation; no live widget or speech playback is mounted, so all messages share the existing text stream and explicit approval flow.
- Speech provider errors retain status/body; missing permissions and invalid credentials return HTTP 424 (failed dependency) with a configuration-required response handled locally by playback, not a server crash, so owners can resolve setup without changing the voice identity.
- Voice preferences use versioned device storage and a cached snapshot for React subscriptions; migrate older autoplay defaults once while preserving explicit mute and subsequent choices.
- `TopBar` renders the profile circle; Cleanbot belongs to both main navigation layouts.
- Cleanbot's single-screen route reuses the oldest owned conversation; legacy histories remain accessible without deletion, and proposal writes run only from explicit approval controls under RLS.
- Phone scroll arrows come from `src/components/cleanism/ScrollHints.tsx` (page hint in the shell, sticky hint in `DialogContent`, `ScrollHintFrame` around any new scrolling row/list): one hook measures edges so arrows only show when more content exists.
- Streaks are weekly and derived, never stored: `src/lib/streaks.ts` computes them from `activeDatesQuery` (keyed under "agenda") so freezes and counts can't drift and un-ticking self-corrects.
- Check-off sound/haptics live in browser-only `src/lib/feedback.ts`, triggered by `TaskCheck`, with per-device on/off prefs in localStorage (device-specific, no schema change).
- Shared interaction motion uses independent CSS scale/translate in src/styles.css, with pointer-only lifts and reduced-motion overrides, so press feedback never conflicts with entrance transforms or adds touch-device hover motion.
- Home-screen support is manifest-only; Firebase's messaging worker handles push, not offline caching. Managed cron claims per-device/date/kind deliveries before sending to avoid duplicates; quiet hours use profile time zones.
- Text and dictation share cost allowances; retired live voice rejects calls so it cannot bypass accounting.

- Keep legacy assistant URLs and database IDs stable to preserve histories/bookmarks.
- Load the shared Hygema personality as bundled raw text for both chat paths.
- Intro icon motion separates entrance, vertical drift and static tilt into nested layers to prevent mobile wobble.
- Intro persistence rules: src/lib/AGENTS.md.
