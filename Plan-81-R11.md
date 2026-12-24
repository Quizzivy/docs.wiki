# R11 — Landing, leads and v1.0 hardening (v1.0.0)

The last release of Phase R. It puts the deck's Landing on the apex `quizzivy.com` (D10), makes
the apex a second origin of the same app, moves join links and QR codes to it, and adds the
consultation form with consent, a privacy notice and an Admin list of requests (D18, DG-06,
DG-57). It then runs the hardening Phase 5 planned and never shipped: the rate-limit suite and
leak review (T-5.2), the accessibility pass (T-5.3), bundle budgets (T-5.4) and the native
Vietnamese review (T-5.8). The query review (T-5.5) shipped in R9. The Landing ships last
because its copy markets every module (70 §2 rule 8).

Screens are compared with `docs/design/deck/Quizzivy Landing.dc.html`. The privacy, status and
Admin consultation pages are not drawn and are built from deck parts (DG-06, DG-57, DG-100).
Branch `work/redesign-r11` is cut from `develop`. External steps (Cloudflare, Google console) are
Thuong's, as in T-R0.8.

> **What it became.** The Landing is a site of its own with no session, so the apex is no second origin
> of the app: there is no hint cookie, no second Google redirect URI, and class links stay on
> `my.quizzivy.com`. "Built ahead of v1.0" below has the decisions. The deliverable, the exit criteria
> and the tasks are kept as they were planned, and the release checklist at the end is the current one.

**Deliverable:** the Landing at `https://quizzivy.com/` in Vietnamese and English, light and
dark, with join by code and a consultation form; the apex as a second app origin (credentialed
CORS, a session hint cookie, a second Google redirect URI); join links and QR codes on the apex;
leads stored with consent for 12 months, emailed to the centre without the phone number, and
listed in the Admin console; a privacy notice and a status page; the rate-limit suite, axe in CI,
bundle budgets, the reviewed Vietnamese copy; the spec at v1.0.

**Exit criteria:**

- The Landing matches the deck at 360, 720, 768, 960, 1024, 1280 and 1440, light and dark, vi and
  en (T-R11.15).
- An anonymous visit to `https://quizzivy.com/` makes no request to the API. A signed-in visit
  lands on the visitor's console. Sign-in, Google sign-in and join work on both origins
  (`apex.live.spec.ts`).
- Every open operation is driven past its limit by the suite, and the leak review of every public
  response is recorded.
- axe reports no serious or critical violation on the routes of T-R11.11. Lighthouse
  accessibility is 95 or more on the eight routes named there.
- Every route's initial JS is within `web/bundle-budgets.json`, and the Landing's is under
  200 KB gzip.
- The native review is applied, and vi and en have the same keys.
- The five canaries pass untouched; every CI step of 70 §8 is green locally, including
  `pnpm e2e:live` and `pnpm e2e:live-apex`.
- Released to production as `v1.0.0`.

**Schema changes** (numbered when T-R11.6 was built, 2026-11-15):

| File | Task | Notes |
|---|---|---|
| `00156_create_leads.sql` | T-R11.6 | new table |
| `00157_add_organization_lead_recipients.sql` | T-R11.6 | R5's settings singleton; constant default |

**Operations:**

| Operation | `x-permission` | Task |
|---|---|---|
| `POST /public/leads` (`submitLead`, the thirteenth open operation, 70 §4.2) | none: open (`security: []`), rate-limited, leak-reviewed | T-R11.6 |
| `GET /admin/leads`, `GET`, `PATCH`, `DELETE /admin/leads/{id}` | `system.leads` | T-R11.6 |
| R5's organization settings: gains `leadRecipients` | `system.settings.write` (unchanged) | T-R11.6 |
| R5's admin summary: gains `newLeads` | unchanged | T-R11.6 |
| Login, Google sign-in, refresh, logout, R5's set-password completion: a second `Set-Cookie` | unchanged | T-R11.1 |

**Order of work.** The hint cookie (T-R11.1) and the leads backend (T-R11.6) come first, and the
locale split (T-R11.12a) early, because every later landing string lands in its file. The root
route (T-R11.3) needs T-R11.1. The landing sections, the form and the pages follow. The apex
infrastructure (T-R11.2) is prepared in parallel and switched on at release. The hardening tasks
(T-R11.10–T-R11.13) run once the product is feature-complete. At most four agents at a time.

**Decisions taken in this file, worth a second look.**

> **2026-11-13.** This file was written when the app was one host,
> `app.quizzivy.com`. It is now two, `my.quizzivy.com` and
> `portal.quizzivy.com`, with a session each and `/join` on the student host
> (spec §5.8, web#51), and the owner has set the Landing aside as a later,
> separate job. Wherever this file says "the app host" or names
> `app.quizzivy.com`, the decision has to be taken again against the two hosts
> before T-R11.1 starts: which host the Landing's sign-in and join links open,
> what the apex's own session is (an origin that is neither host is `any` to the
> API), and which origins CORS and the OAuth client list.

> **2026-11-15. The Landing was built ahead of v1.0.** On 2026-11-14 the owner
> gave the Landing to design, said it opens before v1.0 and is built from the
> proposal pages: `docs/design/deck/proposals/R11 Landing.dc.html`
> (Quizzivy/web#66) and `R11 Privacy and Status.dc.html` (Quizzivy/web#77), in
> `Quizzivy/web`. Each of their open questions was built at its drawn default.
> The decisions of 2026-11-13 were taken as follows, and the section
> "Built ahead of v1.0" below says what each task became. Where a task's text
> further down disagrees with that section, the section is what was built.
>
> - **quizzivy.com is the landing site, not a third host of the app.** Nobody
>   signs in on it and it has no session. It serves the Landing, the privacy
>   notice, the status page and a not-found page, and nothing else.
> - **The site is a build output and a Pages project of its own.** This file
>   decided that the apex serves the same SPA as the app. Built that way,
>   opening the Landing downloaded 326 KiB of JavaScript, gzip, in 58 files,
>   because every page of the one build loads the app's entry first (275 KiB;
>   the Vietnamese strings are 77 KiB of it), against this file's cap of
>   200 KB. Asked on 2026-11-15 "Landing dùng bản build và project Pages
>   riêng?", the owner answered "Project riêng". The site is now
>   `web/dist-landing` (`pnpm build:landing`), 146 KiB on its first load, with
>   its own `index.html`, its own strings and nothing of the app's entry.
> - **A signed-in visitor sees the Landing like anyone.** The page reads no
>   cookie and restores no session, so there is no hint cookie (T-R11.1).
> - **Sign-in and join stay on the app's hosts.** "Đăng nhập" offers the
>   student host and the staff host; a class code opens
>   `https://my.quizzivy.com/join/<code>`; class links and QR codes stay where
>   they are (T-R11.5 is not built). No page links to another host by path.
> - **The API lets the landing origin call two open operations and nothing
>   else.** `LANDING_URL` on the API names the origin; `submitLead` and
>   `getPublicStatus` answer its preflight, without credentials. The origin is
>   not in `CORS_ALLOWED_ORIGINS` and not in the Google client.

- **The apex serves the same SPA as `app.quizzivy.com`, and differs only at `/`.** On the host
  named by `VITE_LANDING_HOST` (`quizzivy.com`), `/` is the Landing. On the app host, `/` keeps
  today's redirect to the console or to `/login`. Every other route is identical on both. The
  Landing's links (`/login`, `/join/:code`, `/privacy`) therefore stay on the apex, and a student
  who opens a join QR finishes signing in and enrolling on the origin they started on.
- **A signed-in visitor on the apex stays on the apex.** Bouncing them to `app.quizzivy.com`
  would drop the in-memory access token mid-flow and split the join journey across two origins.
  `localStorage` is per origin, so theme, language and local answer drafts are kept separately on
  each; drafts are backed by server autosave, so nothing is lost. Console pages carry
  `X-Robots-Tag: noindex` on both hosts.
- **"Signed in?" comes from a non-secret hint cookie, never from a refresh probe.** The API sets
  `quizzivy_signed_in=1; Domain=quizzivy.com; Path=/; Secure; SameSite=Lax` (not `HttpOnly`,
  holding no identity), with the refresh cookie's lifetime, whenever it sets the refresh cookie.
  It clears the hint on logout and on every refused refresh. The Landing calls `/auth/refresh`
  only when the hint is present. Probing on every visit would reach the database for every
  anonymous visitor and crawler, and rotate tokens against open app tabs. A `localStorage` flag
  cannot work, because it is per origin. The hint is a performance hint, never an authorisation
  signal: the refresh cookie still decides.
- **The cross-origin refresh race is the residual R-06 already accepts.** Two tabs on different
  origins refreshing at the same moment can trip reuse detection, exactly as two tabs on one
  origin can today. The hint keeps anonymous visits off `/auth/refresh`, so the apex adds no new
  race for people who are not signed in. A server grace window would be a §5 change and is not
  made here.
- **An anonymous Landing makes no API call at all.** The contact block (phone, email, address)
  reads build-time `VITE_ORG_*` values, not R5's organization settings: R1's `VITE_ORG_NAME` and
  `VITE_ORG_FRONT_DESK_PHONE`, and `VITE_ORG_EMAIL` and `VITE_ORG_ADDRESS`, which T-R11.4b adds.
  R5 keeps these build values as the Landing's source and the front door's fallback. A public
  read of those settings would reach the database on every visit, a crawler's included. The cost
  is that editing the contact details in Admin settings reaches the Landing at the next build
  (O-R11.4). The consultation submit and the `/status` page are the only calls, each on an
  explicit action.
- **The app host keeps probing the session without a hint.** Users signed in before v1.0 hold a
  refresh cookie but no hint until their next refresh. Gating the app host on the hint would sign
  them all out. Only the Landing route is gated.
- **Join links and QR codes move to the apex; nothing else does.** `VITE_PUBLIC_ORIGIN`
  (`https://quizzivy.com`) builds the class link and the QR payload. Old `app.quizzivy.com/join/…`
  links and printed QR codes keep working, because the route exists on both hosts. Email links
  (R5's set-password link, R7's notifications) stay on the app host, where the consoles have
  always lived.
- **Testimonials render only with recorded consent, and never as placeholders.** DG-100's interim
  is "placeholder testimonials until consent". On a production page, a quote with a name that
  nobody said is a fabricated review. The section reads a static list whose entries each carry a
  `consentRecordedAt`, and it is hidden while the list is empty (O-R11.2).
- **Marketing copy states what shipped.** The deck's copy predates several releases. Features says
  "Five question types", where R6 shipped more. FAQ 1 says students "create an account", but only
  Google sign-in creates one. FAQ 5 describes a reset flow that R5 changed. The product mock's
  address pill reads `quizzivy.com/admin` for a teacher dashboard. Each line is rewritten to match
  the product (vi first), and the PR lists every sentence that departs from the deck.
- **A lead submission always answers `202 {received: true}`.** Nothing is echoed. Validation
  names only the field. Per-IP limits answer 429. Two cases are dropped silently and still answer
  202: a honeypot field that was filled, and a phone number with three requests in the last
  24 hours. A 429 there would tell anyone that a number had been used. There is no captcha: it
  would add a third party and bot detection to a form with a few requests a day.
- **Consent is part of the contract.** The request must carry `consent: true` and a
  `privacyNoticeVersion` from an enum (the first is `2026-11`, the month the notice was drawn), so the schema refuses anything
  else. Both are stored with the lead. Changing the notice adds an enum value, and the stored
  version says what each person agreed to.
- **The notification email carries no phone number.** It gives the first name, the interests, who
  the course is for, the best time to call, and a link to `/admin/leads/{id}`, which needs an
  admin session. The person agreed to a call back, not to their number sitting in several
  inboxes (the same rule as R5's data-export link and D15).
- **A lead stores no IP address or user agent.** The rate limiter already holds the IP, in memory
  only. The lead holds what the form asked for, the consent, and its handling. The retention
  sweep deletes leads after 12 months (D18), and an admin can delete one on request.
- **Consultation requests sit under the Admin console's People group**, as "Consultation
  requests", behind the hidden `system.leads` key (70 §4.1), with a count badge of new requests
  like the Users badge. DG-57 names no place for them. People is where the Admin console lists
  the other humans it tracks.
- **Locale files split by surface, keys unchanged.** Today both locales (about 260 KB of JSON)
  sit in the entry chunk. That alone would break any honest Landing budget. The files split by
  top-level key into `common`, `auth`, `landing`, `student`, `teacher` and `admin`. `common` stays
  in the entry, and each tree loads its surface for the active language before rendering, merged
  into the one `translation` namespace. No `t()` call site changes, and the copy-pinned tests load
  every surface in setup. The split is its own mechanical PR.
- **Budgets are measured, then pinned; the Landing's has a ceiling.** Each route's budget is its
  R11 measurement plus 10%, in `web/bundle-budgets.json`. Raising a budget is a reviewed change to
  that file. The Landing may not exceed 200 KB gzip whatever the measurement, because it is the
  page a stranger opens cold on a phone.
- **The rate-limit suite is a Go end-to-end test over the contract, not a Playwright spec.**
  Limits are server behaviour. The suite reads `api/openapi.yaml`, so a new open operation without
  a case fails the build. The web's 429 states are unit-tested with the screens that show them.
- **`/status` is a real page.** The deck's footer links "Status" to the maintenance frame (DG-100).
  `/status` reads `GET /public/status` (R1) when visited, and says "All systems normal", shows the
  scheduled window, or shows R1's maintenance content.

---

## What is left for v1.0 (2026-12-23)

The Landing, the form, the notice, the status page and the Admin's list shipped in v0.13.9 and
v0.13.10, and T-R11.1, T-R11.3 and T-R11.5 are not built, by the decisions below. The epic is
Quizzivy/docs#86. Left when the work started again:

| Task | Issue |
|---|---|
| T-R11.10 | Quizzivy/api#185 |
| T-R11.11 | Quizzivy/web#263 |
| T-R11.12b | Quizzivy/web#262 |
| T-R11.2's leftovers: the share picture, `noindex` on the app's hosts, reading the sites after a deploy | Quizzivy/web#264 |
| A second tab after a sign-out | Quizzivy/web#4 |
| T-R11.13 | Quizzivy/web#265 |
| T-R11.15: the v1.0 sweep; the Landing's comparison was made when it was built | Quizzivy/web#266 |
| T-R11.14 | Quizzivy/docs#85 |
| T-R11.16 to T-R11.23: eight changes from the design review, added on 2026-12-24 | Quizzivy/web#293 to Quizzivy/web#300 |

T-R11.2's leftovers were built in Quizzivy/web#277: `og:image` (`share.png`, from
`docs/design/landing/share.html` in the web repository), `X-Robots-Tag: noindex` on `my.` and
`portal.`, and the step "Read the sites back" in the web's `deploy.yml`, which stands in for
`verify-deployment.mjs`.

**A second tab after a sign-out** (Quizzivy/web#4). The owner chose the mechanism on 2026-12-23: a
sign-out in one tab signs out the browser's other tabs of that host, by a `BroadcastChannel`
message (spec §5.2). A paper open in the other tab closes too. It saves 1.5 seconds after each
answer, so what was typed in that last moment is all that can be lost. A teacher's form left
unsaved in the other tab goes too: its draft on the computer was already removed by the sign-out,
and the text on the screen was lost at the next sign-in.

---

## Built ahead of v1.0 (2026-11-15)

Pull requests: the contract in `Quizzivy/sdk`, the server in `Quizzivy/api`,
the pages in `Quizzivy/web`. The hardening tasks T-R11.10 to T-R11.15 stay
with v1.0, except what a new open operation obliges (its rate limit and its
leak review, in the API's pull request).

| Task | State | What was built, and what moved |
|---|---|---|
| T-R11.1 | not built | No session on the landing site, so no hint cookie. It is needed only if a signed-in visitor is to be sent to their console (the Landing's question Q6). |
| T-R11.2 | part, the rest is hosting | The API's optional `LANDING_URL`: that origin may call `POST /public/leads` and `GET /public/status`, preflight included, with `Access-Control-Allow-Origin`, `Retry-After` exposed and no `Access-Control-Allow-Credentials`; every other path answers it no CORS header, and the API refuses to start when the origin is also in `CORS_ALLOWED_ORIGINS` or is a web host. No second Google redirect URI, no credentialed origin, no `live-apex` suite: `landing.spec.ts` (stubbed) opens the site's build on a fourth origin. `LANDING_URL` is a list separated by commas, so the Pages project's `pages.dev` host can be admitted for a test of the form before the domain is attached and taken out again; production holds `https://quizzivy.com` alone. `deploy.yml` builds and checks both outputs from one commit before it deploys either, the app first, then the site to the Pages project the repository variable `LANDING_PAGES_PROJECT` names (`quizzivy-landing`, created 2026-11-15). The site's `robots.txt` and `sitemap.xml` (`/` and `/privacy`) are written by its build and name `https://quizzivy.com` (`VITE_LANDING_URL`), the Landing and the notice set a canonical link to it, and `landing.headers` sends `X-Robots-Tag: noindex` on the project's `pages.dev` hosts. Still to do with the opening or with v1.0: DNS and the custom domain for `quizzivy.com`, `www` sent on to it, `X-Robots-Tag` on the app's hosts, and `verify-deployment.mjs` reading the Landing. |
| T-R11.3 | built, changed | No root route in the app: the site is a build of its own (`web/vite.landing.config.ts`, `web/landing.html`, entry `src/features/landing/main.tsx`). It reads its page from the address (`/`, `/privacy`, `/status`, else the not-found page) without a router, and its links into the app are written with the host, from `VITE_STUDENT_APP_URL` and `VITE_STAFF_APP_URL`. No `RootRoute`, no `hint.ts`, no `VITE_LANDING_HOST`, no session: an anonymous visit makes no request to the API (`tests/e2e/landing.spec.ts`). The app's router, boot and `router-chunks.test.ts` are untouched; `tests/integration/landing-bundle.test.ts` holds the Landing's first load under 200 KB and holds the app out of the site's build. |
| T-R11.4a, T-R11.4b | built as drawn | The header on the colour with three links ("Dành cho bạn" is gone with its section), EN/VI, the theme, "Đăng nhập" as a menu of two choices, "Đăng ký tư vấn"; below 960 a menu panel, which below 720 also holds the sign-ins, the language and the theme. The hero with the photo, the join box (the app's own rules, opening the student host). Four steps, three rows, the fair-tests band, the consultation panel, the five questions, the footer. Not built: the role tabs and the feature cards (replaced by the steps and rows), the eyebrow, the product mocks, the testimonials section (O-R11.2). The centre's lines come from `VITE_ORG_NAME`, `VITE_ORG_FRONT_DESK_PHONE`, `VITE_ORG_EMAIL`, `VITE_ORG_ADDRESS` and its English form `VITE_ORG_ADDRESS_EN`. The Landing's type sizes are written in the feature, not added to `@theme`. Meta: the tab's title per language, a description and Open Graph title and description in the site's own `landing.html`, and the canonical link and `og:url` of T-R11.2. The picture shown when the link is shared (`og:image`) is not drawn and stays with v1.0. |
| T-R11.5 | not built | Class links and QR codes stay on the student host (the Landing's question Q7). |
| T-R11.6 | built, changed | As written, with: `privacyNoticeVersion` starts at `2026-11`; a request is dropped, and still answered 202, when it fills `website` or when its number already has two stored requests from the last 24 hours; the email names the given name only (the last word of the name for a request sent in Vietnamese, the first for one sent in English) and links to the staff host; the sweep writes `retention.leads_removed`; `leadRecipients` is optional in the settings' input, as `limits` is; `LANDING_URL` (T-R11.2). |
| T-R11.7 | built as drawn | The fields, the box to tick with its link to `/privacy` in a new tab, the honeypot, one mistake at a time (name, phone, box), and the four states. The select is the browser's own. The form's type equals the contract's `LeadInput`. |
| T-R11.8 | built, changed | `/privacy` and `/status` are pages of the landing site only, not of the app's hosts. The notice is the drawn text: version `2026-11`; requests kept on Quizzivy's server in Ho Chi Minh City, encrypted backups with Cloudflare, email through Resend; consent under Law No. 91/2025/QH15; no time to answer a request is promised. It has had no legal review (O-R11.1). The status page has five states: checking, all normal, an update is planned, being updated (the app's maintenance page with "Về trang chủ"), could not check; it asks once on opening and again only on "Kiểm tra lại". |
| T-R11.9 | built | `/admin/leads` and `/admin/leads/:id`, which the email links to and which opens that request's sheet. |
| T-R11.12a | not needed for the Landing | The landing site has its own strings (`web/src/features/landing/locales/`), Vietnamese with the page and English on the first switch, so they add nothing to what a student or a teacher downloads. The few lines it shares with the app (the not-found page, the maintenance words, the theme button) are copies a test holds equal to the app's. The split of the app's strings by surface is still T-R11.12a's, for v1.0. |
| T-R11.12a | built, changed (Quizzivy/web#109) | After the Landing, for the app's own strings (owner, 2026-11-15, Quizzivy/docs#2 F-41): `locales/{vi,en}/{common,auth,student,teacher,admin}.json`, keys unchanged, split by key rather than by top-level namespace, with no `landing` file. Only the Vietnamese `common` is bundled; each tree's first route awaits its surface, `/admin` the teacher's and the Admin's. What every page downloads first fell from 279,582 to 209,241 bytes gzip, a student's home from 349,725 to 284,023, the reader budget from 224,597 (of its 225,280) to 158,884. The task's box below says how each line was met. |

---

### T-R11.1 — The session hint cookie
**Depends on:** —
**Touches:** `server/internal/modules/identity/http/{cookie.go,auth.go,google.go}`, R5's set-password completion handler, `server/internal/platform/config/config.go`, `server/internal/platform/config/tests/`, `server/internal/modules/identity/http/tests/cookie_test.go`, `api/openapi.yaml` (the `Set-Cookie` descriptions on login, Google sign-in, refresh, logout and set-password), generated code, `.env.example`, Quizzivy/infra `vps/app.env`
**Size:** S
**Done when:**
- [ ] Config `SESSION_HINT_COOKIE_DOMAIN`: a bare domain (no scheme, port or path; startup refuses
      anything else). Empty means a host-only cookie, which is what local development on
      `localhost` needs. `.env.example` documents it, and Quizzivy/infra `vps/app.env` sets
      `quizzivy.com`.
- [ ] `sessionHintCookie` builds `quizzivy_signed_in=1` with `Path=/`, the configured `Domain`,
      `Secure` from `REFRESH_COOKIE_SECURE`, `SameSite=Lax`, no `HttpOnly`, and `Max-Age` equal
      to the refresh TTL. `clearSessionHintCookie` sets the same attributes with `Max-Age=-1`.
- [ ] Every response that sets the refresh cookie also sets the hint: login, Google sign-in,
      refresh, and R5's set-password completion when it signs the user in. Logout clears both.
      Every refused refresh (401) clears the hint.
- [ ] Two cookies need two `Set-Cookie` headers, which the generated single-header response types
      cannot write. Those responses use visitors that add both, as `clearedSession` does for
      logout today.
- [ ] Tests: the attributes; set on each path; cleared on logout and on each refusal outcome
      (unknown, expired, reused, revoked, disabled); host-only when the domain is empty; config
      refusal.
- [ ] `client.refresh.test.ts` is untouched. No web code reads the hint before T-R11.3.

---

### T-R11.2 — The apex as a second origin
**Depends on:** T-R11.1
**Touches:** Quizzivy/infra `vps/app.env` (`CORS_ALLOWED_ORIGINS`, `GOOGLE_REDIRECT_URI`, `SESSION_HINT_COOKIE_DOMAIN`), `server/internal/platform/httpx/tests/cors_test.go`, `web/public/{_headers,robots.txt (new),sitemap.xml (new)}`, `.github/workflows/deploy.yml` (`VITE_LANDING_HOST`, `VITE_PUBLIC_ORIGIN`), `.env.example`, `scripts/{verify-deployment.mjs,verify-google.sh}`, `web/playwright.config.ts` (the `live` project ignores the apex spec), `web/tests/support/apex/playwright.config.ts` (new, the `live-apex` project), `web/vite.config.ts` (`preview.allowedHosts`), `web/package.json` (`e2e:live-apex`), `.gitignore` (`dist-apex/`), `.github/workflows/ci.yml` (the `e2e-live` job's second API and apex step), `web/tests/e2e/apex.live.spec.ts` (new), [`docs/setup/dns.md`](Setup-DNS), [`docs/plan/00-overview.md`](Plan-00-Overview) §4.1, [`docs/plan/30-risks.md`](Plan-30-Risks) (R-07)
**Size:** M
**Done when:**
- [ ] `CORS_ALLOWED_ORIGINS` is exactly `https://app.quizzivy.com,https://quizzivy.com`: credentialed
      and exact-origin, as `httpx.CORS` already does. `cors_test.go` covers both origins,
      preflights for `PATCH` and `DELETE`, and refuses `https://www.quizzivy.com` and
      `http://quizzivy.com`.
- [ ] `GOOGLE_REDIRECT_URI` lists `https://app.quizzivy.com/auth/google/callback` and
      `https://quizzivy.com/auth/google/callback`. `loadGoogle` already splits the list, and
      exchange-time matching stays exact. `verify-google.sh` checks both against T-R0.8's Google
      console entry.
- [ ] Cloudflare (Thuong), documented in [`docs/setup/dns.md`](Setup-DNS):
      - `quizzivy.com` added as a custom domain of the existing Pages project
      - `www.quizzivy.com` 301-redirected to the apex by a Redirect Rule
      - both proxied
- [ ] `_headers`:
      - `https://app.quizzivy.com/*` sends `X-Robots-Tag: noindex`
      - the console, auth and join paths (`/app/*`, `/teacher/*`, `/admin/*`, `/login`,
        `/auth/*`, `/join/*`, `/set-password`, `/change-password`) send it on every host
      - the CSP is unchanged: `connect-src` already names `https://api.quizzivy.com`
- [ ] `robots.txt` allows `/` and `/privacy` and disallows the console trees. `sitemap.xml` lists
      `https://quizzivy.com/` and `https://quizzivy.com/privacy`.
- [ ] `verify-deployment.mjs` smokes both origins: the SPA shell at `/`, `/login`, and a
      credentialed preflight to the API from each origin.
- [ ] `apex.live.spec.ts` runs in its own Playwright project, `live-apex`, never in `live`. The
      existing build bakes in `VITE_API_BASE_URL=http://localhost:8080` and the existing API
      allows only `http://localhost:4173`, so the apex cannot share them without breaking the
      localhost live specs. Like `e2e:content`, it has its own config,
      `web/tests/support/apex/playwright.config.ts`:
      - its own `webServer`: a separate build (`--outDir dist-apex`) with
        `VITE_API_BASE_URL=http://api.quizzivy.test:8081`, `VITE_LANDING_HOST=quizzivy.test` and
        `VITE_PUBLIC_ORIGIN=http://quizzivy.test:4174`, previewed on port 4174
      - Chromium with
        `--host-resolver-rules="MAP quizzivy.test 127.0.0.1, MAP *.quizzivy.test 127.0.0.1"`
        (`.test` names, as AGENTS allows); the preview accepts `quizzivy.test` and
        `app.quizzivy.test` (Vite `preview.allowedHosts`)
      - `web/playwright.config.ts`'s `live` project gains `testIgnore` for `apex.live.spec.ts`
      - `pnpm e2e:live-apex` runs it
- [ ] A second API process serves the apex on `:8081`, from the same binary and database, with
      `API_PORT=8081`, `CORS_ALLOWED_ORIGINS=http://quizzivy.test:4174,http://app.quizzivy.test:4174`,
      `SESSION_HINT_COOKIE_DOMAIN=quizzivy.test` and `REFRESH_COOKIE_SECURE=false`. In
      `ci.yml`'s `e2e-live` job, a step starts it after the first API, waits for its `/healthz`,
      and runs `pnpm e2e:live-apex` after `pnpm e2e:live`; the failure log prints both APIs'
      output. The `:8080` API and its env are unchanged.
- [ ] The spec needs a reason under AGENTS' live rule, and has one: the claim is that the two
      origins and the API meet. Cases:
      - an anonymous apex `/` shows the Landing with no API request
      - sign in on the app host, then open the apex `/`: the console opens on the apex
      - sign out on the apex, then open the apex `/`: the Landing, with the hint gone
      - the Landing's join box leads to `/join/:code` on the apex, where sign-in and enrolment
        finish
- [ ] [`00-overview.md`](Plan-00-Overview) §4.1 describes both origins, the hint cookie and why the refresh cookie
      stays host-only. R-07's checklist is re-run on both origins, with the result in the PR.

---

### T-R11.3 — The root route: Landing for visitors, console for the signed-in
**Depends on:** T-R11.1, T-R11.12a
**Touches:** `web/src/app/RootRoute.tsx` (new), `web/src/app/router.tsx`, `web/src/app/guards/HomeRedirect.tsx`, `web/src/app/boot/` (R1), `web/src/lib/session/hint.ts` (new), `web/src/features/landing/pages/LandingPage.tsx` (new, frame only), `web/tests/units/app/root-route.test.tsx` (new), `web/tests/e2e/landing.spec.ts` (new), `web/playwright.config.ts` (the stubbed build's `VITE_LANDING_HOST` and the `chromium` project's host-resolver rule), `web/vite.config.ts` (`preview.allowedHosts`), `web/tests/integration/router-chunks.test.ts`
**Size:** S
**Done when:**
- [ ] `hint.ts` reads `quizzivy_signed_in` from `document.cookie`, inside try/catch.
- [ ] `RootRoute` at `/`, when `location.hostname === import.meta.env.VITE_LANDING_HOST`:
      - hint absent: the lazy Landing, and R1's boot skips its session probe for this route
      - hint present: the boot's single-flight refresh (the same client promise); on success,
        `navigate(homePathFor(principal), { replace: true })`; on 401, the Landing (the API has
        cleared the hint)

      On any other host, `/` behaves as `HomeRedirect` does today.
- [ ] `router-chunks.test.ts` gains `LANDING = /\/features\/landing\//`:
      - landing modules are out of the entry chunk
      - the landing chunk graph holds no teacher, admin, student or focus-layout module, and no
        `@tiptap`, `prosemirror`, `parse5` or `@dnd-kit` module
      - every existing assertion is kept
- [ ] `landing.spec.ts` (stubbed, chromium): the one stubbed build (`web/playwright.config.ts`'s
      `webServer` env) sets `VITE_LANDING_HOST=quizzivy.test`, the `chromium` project maps
      `quizzivy.test` to 127.0.0.1 with `--host-resolver-rules`, and the preview accepts that host.
      An anonymous visit to `http://quizzivy.test:4173/` issues no request to the API origin
      (`page.on("request")`), and with a stubbed hint and refresh it lands on `/teacher`. Other
      specs keep `localhost`, where `/` is unchanged, and the build's `VITE_API_BASE_URL` is
      unchanged.
- [ ] Unit tests: each branch of `RootRoute`, and the boot skipping its probe only on the Landing.

---

### T-R11.4a — Landing: frame, header, hero and join, features, roles
**Depends on:** T-R11.3
**Touches:** `web/src/features/landing/` (`pages/LandingPage.tsx`, `components/{LandingHeader,MobileMenu,Hero,JoinBlock,ProductMocks,Features,Roles}.tsx`), `web/src/index.css` (landing type tokens), `web/tests/units/styles/tokens.test.ts`, `web/src/lib/i18n/locales/{vi,en}/landing.json`, `web/tests/units/landing/` (new)
**Reuses:** R1's segmented control, theme preference, sheet, `Brand`; `features/join/code.ts`
**Size:** M
**Done when:**
- [ ] Frame: base type 15/1.55, a 1200px container, breakpoints under 720 (mobile) and from 960
      (wide), and the h1 step at 1100. The Landing sizes R1 deferred join `@theme` as tokens
      (h1 38/48/58, h2 28/38), pinned by the token test. Smooth scrolling applies only without
      reduced motion.
- [ ] Header, sticky and 64px:
      - the logo (colour or on-dark by theme) linking to `#top`
      - from 960, the anchors Features, For you, Fair tests, FAQ
      - EN/VI through R1's `setLocale`, with Vietnamese the default (DG-100)
      - the theme toggle on R1's persisted preference
      - "Sign in" (outline, from 720) to `/login`
      - "Book a consultation" (primary) to `#consult`
- [ ] Below 960, a menu button opens a sheet with the anchors and Sign in: focus trapped, Esc and
      any link close it (DG-100, extrapolated and listed).
- [ ] Hero:
      - the eyebrow pill with a static lime dot, the h1 and the subtitle
      - the join block: label; a 48px monospace upper-case input normalised by `code.ts` to the
        §6 alphabet, capped at 8 and dashed after 4; the placeholder `K7QM-2PXA` (DG-02)
      - at 8 characters, the success border and the enabled "Join class", which opens
        `/join/K7QM-2PXA` (the deck drops the code; we pass it)
      - an incomplete submit shows "Enter all 8 characters." (DG-02's invalid state,
        extrapolated)
      - the helper line with Sign in and "book a free consultation"
- [ ] Product mocks: `aria-hidden`, drawn from tokens, keeping a light paper surface in dark mode
      (DG-35); the address pill reads `quizzivy.com/teacher`.
- [ ] Features: six cards on the `sidebar` band, with copy true to the product (this file's
      decision).
- [ ] Roles: tabs Teachers, Students and Centre admins, following the WAI-ARIA tabs pattern
      (arrow keys, `aria-selected`), each panel as the deck draws it.
- [ ] Unit tests: the join normalisation and route, the menu's focus and Esc, the tabs' keyboard,
      the language switch, the theme toggle persisting.
- [ ] Keys are vi first, with en from the deck where the copy is still true, all in
      `landing.json`.

---

### T-R11.4b — Landing: integrity, testimonials, FAQ, footer and meta
**Depends on:** T-R11.4a
**Touches:** `web/src/features/landing/components/{Integrity,Testimonials,Faq,LandingFooter}.tsx`, `web/src/features/landing/content/testimonials.ts` (new), `web/src/features/landing/useLandingMeta.ts` (new), `web/index.html`, `web/public/og/quizzivy-og.png` (new, 1200×630 from `docs/design/brand/png/quizzivy-logo-horizontal-color-2400.png`), `web/src/lib/config.ts` (`VITE_ORG_EMAIL`, `VITE_ORG_ADDRESS`), `.env.example`, `.github/workflows/deploy.yml` (repository `vars`), `web/src/lib/i18n/locales/{vi,en}/landing.json`, `web/tests/units/landing/`
**Size:** M
**Done when:**
- [ ] `lib/config.ts` gains `orgEmail` (`VITE_ORG_EMAIL`) and `orgAddress` (`VITE_ORG_ADDRESS`)
      beside R1's `orgName` and `frontDesk`. The Landing's phone is R1's front-desk phone
      (`VITE_ORG_FRONT_DESK_PHONE`). `.env.example` documents the two new values as public,
      `deploy.yml` passes them from repository `vars`, and an unset value hides its line (DG-41).
- [ ] Integrity: the inverted band (`--primary` background, `--primary-fg` text), the eyebrow in
      lime, the h2, the subtitle, and the four cards (fullscreen and focus; no copy and paste;
      "Flags, not accusations"; a full timeline), worded per D8.
- [ ] Testimonials: rendered from `testimonials.ts`, whose entries each carry `quote {vi, en}`,
      `name`, `role {vi, en}` and `consentRecordedAt`. The section is hidden while no entry has
      consent (this file's decision). Initials follow DG-22.
- [ ] FAQ: an 820px column and a single-open accordion with the first item open. Each question is
      a button with `aria-expanded` and `aria-controls`. Answers 1, 4 and 5 are rewritten to match
      the product (Google creates an account; the centre controls Google sign-in; R5's reset
      flow).
- [ ] Footer:
      - the logo and the about text
      - Product (anchors), Get started (`/login`, `/join`, `#consult`), and Help (`/status`,
        `#faq`, the `mailto:` from `VITE_ORG_EMAIL`)
      - a "Privacy" link to `/privacy`, which the deck lacks (D18, listed for DG-06)
      - the bottom bar with "© {year} Quizzivy" and the address from `VITE_ORG_ADDRESS`
      - every line whose value is unset is hidden
- [ ] Meta:
      - `index.html` keeps product-level `<title>` and description for both hosts, and gains
        static Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url
        https://quizzivy.com/`), since most scrapers do not run JavaScript
      - `useLandingMeta` sets `document.title`, the description, `<link rel="canonical">` and
        `html[lang]` per language while the Landing is mounted, and removes the canonical link on
        unmount
- [ ] Unit tests: testimonials hidden without consent and shown with it; FAQ keyboard and
      single-open; footer lines hidden when unset; canonical link lifecycle.

---

### T-R11.5 — Join links and QR codes on the apex
**Depends on:** T-R11.2
**Touches:** `web/src/features/join/code.ts`, R4's class detail join-code card and QR dialog (`web/src/features/classes/`), R5's Admin classes join-code column and dialog, `.env.example`, `.github/workflows/deploy.yml`, `web/tests/units/join/code.test.ts`, `web/tests/units/classes/`
**Size:** S
**Done when:**
- [ ] `publicJoinUrl(code)` returns `${VITE_PUBLIC_ORIGIN}/join/${formatted}`, falling back to
      `window.location.origin` when the variable is unset (development). It is the only builder of
      join links. A unit test greps `web/src` for another `"/join/"` concatenation.
- [ ] Copy link, the QR payload and the QR download (R4's "for slides or Zalo") use it, in the
      Teacher and Admin consoles.
- [ ] Existing `app.quizzivy.com/join/…` links keep resolving. `join.spec.ts` covers an old-host
      link.
- [ ] Release notes say that new links use `quizzivy.com` and that printed codes and old links
      still work.

---

### T-R11.6 — Leads: storage, the public operation, email, retention and the Admin API
**Depends on:** R5's email outbox, organization settings, retention sweep and data export
**Touches:** `migrations/NNNNN_create_leads.sql`, `migrations/NNNNN_add_organization_lead_recipients.sql` (both new), `server/internal/modules/leads/` (new: `domain/{lead,commands,errors,repository}.go`, `application/{app.go,command/{submit,update,delete}.go,query/{list,get}.go}`, `repositories/leads.go`, `http/{public,admin}.go`), `server/internal/core/wiring/leads.go` (new), `server/internal/core/router/{modules.go,server.go,ratelimits.go}`, `server/internal/core/router/tests/{auth_middleware_test.go,public_routes_test.go}`, `api/openapi.yaml` (tags `public`, `admin-leads`), generated code, `server/internal/platform/email/templates/{vi,en}/lead_received.tmpl` (new), R5's retention sweep (`server/internal/core/maintenance/{retention.go,tests/retention_test.go}`), R5's organization settings and admin summary, R5's data export, `server/internal/modules/audit/domain/{actions,categories}.go`, `web/src/lib/i18n/locales/{vi,en}/admin.json` (`audit.action.lead.*`; `{vi,en}.json` if T-R11.12a has not landed, whose split puts them in `admin.json`), `server/internal/platform/db/tests/{constraints,privileges}_test.go`, [`docs/plan/20-data-model.md`](Plan-20-Data-Model)
**Size:** L
**Done when:**
- [ ] `create_leads`, `app.leads`:
      - `id uuid PK DEFAULT uuidv7()`
      - `full_name text` (1–120, trimmed), `phone_digits text CHECK (phone_digits ~
        '^[0-9]{9,15}$')`
      - `interests text[] NOT NULL DEFAULT '{}'` with a CHECK that it is contained in
        `{ielts, toeic, communication, kids, business}`
      - `course_for text CHECK IN ('self','child','company')`, `call_time text CHECK IN
        ('any','morning','afternoon','evening')`, `locale text CHECK IN ('vi','en')`
      - `privacy_notice_version text NOT NULL`, `consented_at timestamptz NOT NULL`
      - `status text NOT NULL DEFAULT 'new' CHECK IN ('new','contacted','closed')`, `note text`
        (≤ 1,000), `handled_by` FK users `SET NULL`, `handled_at`
      - `created_at`, `updated_at` (trigger)
      - indexes `(created_at DESC)`, `(status, created_at DESC)` and `(phone_digits,
        created_at DESC)`

      The app role gets `SELECT, INSERT, UPDATE, DELETE`. The maintenance role gets `SELECT,
      DELETE`: the sweep's `DELETE … WHERE created_at < $1` reads the rows it deletes, so
      `DELETE` alone fails with 42501. This is R11's grant for the widened sweep (70 D16), and
      `privileges_test.go` pins both roles' grants on `leads`. Down drops the table.
- [ ] `add_organization_lead_recipients` adds `lead_recipients text[] NOT NULL DEFAULT '{}'` with
      `CHECK (cardinality(lead_recipients) <= 5)` to R5's settings singleton. The constant default
      needs no fill trigger. Down drops the column.
- [ ] `POST /public/leads` (`submitLead`, tag `public`, `security: []`, no `x-permission`,
      `x-max-body-bytes: 4096`):
      - request: `fullName` (1–120), `phone` (`^[0-9 +().-]{9,20}$`), `interests` (unique enum
        items, ≤ 5), `courseFor`, `callTime`, `locale`, `consent` (`enum: [true]`),
        `privacyNoticeVersion` (`enum: ["2026-11"]`), and `website` (≤ 200, the honeypot)
      - response: `202 {received: true}`; validation errors name only fields
      - the handler normalises the phone to digits: 9–15 digits, else a field error; this rule
        is one the schema cannot express
      - a filled honeypot, or a third lead for the same digits within 24 hours (two are already
        stored), answers 202 without storing, and logs `lead_dropped` with the reason and no personal data
      - otherwise, one transaction inserts the lead and enqueues one `lead_received` email per
        configured recipient (R5's outbox `template` CHECK allows only `[a-z_]`)
- [ ] `RateLimits()` adds `POST /public/leads` at 3 a minute and 10 an hour per IP.
      `AssertPublicRoutesLimited` passes. The open-operation pin in `auth_middleware_test.go`
      gains `submitLead` (`POST /public/leads`), the twelfth as built ahead of R7 (70 §4.2: six at
      v0.6.0, seven after R1, eleven after R5), with its one-line justification (the list's name
      follows its count).
- [ ] Leak review in the PR: the response is constant; the dropped paths run the same phone lookup
      and differ only by the skipped insert; no error reveals a known number, a recipient or the
      honeypot.
- [ ] Email `lead_received` (`templates/{vi,en}/lead_received.tmpl`), vi and en (the recipient's
      locale, else the organisation default):
      - subject "New consultation request · {first name}"
      - the interests, who the course is for, the best time to call and the received time
      - a link to `/admin/leads/{id}` on the staff host (`STAFF_APP_URL`)
      - never the phone number or the full name; a test asserts the outbox payload holds neither
      - no recipients means no email
- [ ] Admin operations (`system.leads`):
      - `GET /admin/leads?status=&q=&page=&limit=` → `{items: [{id, fullName, phone, interests,
        courseFor, callTime, locale, status, note, createdAt, handledBy: {id, name} | null,
        handledAt}], page, total}`; `q` matches the name (accent-insensitive through
        `app.immutable_unaccent(lower(…))`) or the phone digits
      - `GET /admin/leads/{id}`
      - `PATCH /admin/leads/{id} {status?, note?}`, which sets `handled_by` and `handled_at` on a
        status change
      - `DELETE /admin/leads/{id}`
      - updates and deletes are audited through the data-modifying CTE pattern (`lead.updated`,
        `lead.deleted`). The update's diff is `{status: {old, new}, noteChanged: true}` only, and
        the delete's holds the lead id only: never the note, the name or the phone, because an
        append-only row outlives the lead's 12 months (D16, D18)
      - add `audit.action.lead.updated` and `audit.action.lead.deleted` keys (vi first) in
        `admin.json`, list both in `audit/domain/actions.go`, and map the entity `lead` in
        `audit/domain/categories.go` as an explicit All-only entry, like the organization and
        retention entries (leads are not accounts)
- [ ] R5's organization settings accept `leadRecipients` (≤ 5, `format: email`). R5's admin summary
      gains `newLeads`, null without `system.leads`.
- [ ] Retention: R5's `retention-sweep` gains a step that deletes leads created more than 12 months
      ago, as `quizzivy_maintenance`, and counts them in its System audit row and its dry run. The
      12 months is D18's, not a setting. Scheduled runs apply only while `RETENTION_SWEEP_ENABLED`
      is `true` (70 D16), so the release checklist verifies it (O-R11.5). R5's data export
      includes `leads`, formula-escaped.
- [ ] Tests:
      - unit: phone normalisation, honeypot, the repeat cap
      - integration: insert and `lead_received` outbox rows; no phone in the payload; the sweep,
        run as `quizzivy_maintenance`, deletes at 12 months and keeps younger leads; PATCH
        handling fields; DELETE audited; no audit row holds the note, name or phone
      - contract: `consent: false` and an unknown notice version refused
      - access: a teacher gets 403 on every admin operation, and a custom role cannot be granted
        `system.leads` (R2's hidden-key rule)
- [ ] [`20-data-model.md`](Plan-20-Data-Model) gains `leads` and a deviation row for personal data held outside `users`,
      with its consent and retention.

---

### T-R11.7 — Consultation form
**Depends on:** T-R11.6, T-R11.4a
**Touches:** `web/src/features/landing/components/{Consultation,ConsultationForm,InterestChips,ConsultationSent}.tsx`, `web/src/features/landing/{api.ts,input.ts}`, `web/src/lib/i18n/locales/{vi,en}/landing.json`, `web/tests/units/landing/consultation.test.tsx` (new)
**Size:** M
**Done when:**
- [ ] The `#consult` band has two columns from 960.
      - Left: the eyebrow, h2 and subtitle; the contacts: phone (`VITE_ORG_FRONT_DESK_PHONE`),
        email (`VITE_ORG_EMAIL`) and address (`VITE_ORG_ADDRESS`), each hidden when unset.
      - Right: the form card.
- [ ] Fields, as the deck draws them:
      - Full name and Phone, side by side when there is room
      - Interested in: chips as toggle buttons with `aria-pressed`
      - The course is for: Myself, My child or My company (segmented, a radiogroup)
      - Best time to call: R1's select
- [ ] A consent checkbox, unchecked, above the submit (DG-06, extrapolated and listed): "I agree
      that {org} may use my name and phone number to call me back about courses, as described in
      the privacy notice." The notice link opens `/privacy` in a new tab (`rel="noopener"`). The
      deck's privacy line stays under the button.
- [ ] The honeypot `website` field is off-screen, `tabindex="-1"`, `autocomplete="off"` and
      `aria-hidden`.
- [ ] Validation as the deck: nothing until the first submit, then live. One error at a time, in a
      `role="alert"` line: the name, then the phone (9 digits or more), then consent ("Please
      agree to be contacted before sending."). The invalid inputs get the danger border.
- [ ] States (DG-101, extrapolated and listed):
      - submitting: the button disabled, reading "Sending…"
      - sent: "Thanks, we got it", "An adviser will call {name} within one working day.", and
        "Send another request", which resets everything
      - 429: "Too many requests from this connection. Try again in {n} minutes."
      - network or server error: "We couldn't send your request. Please try again, or call
        {phone}."
- [ ] The zod input carries `Expect<Equal<…>>` against the generated request type, and
      `privacyNoticeVersion` is taken from the generated enum.
- [ ] Unit tests: the validation order; consent required; the payload, including a trimmed name and
      the chips; each state; the honeypot never rendered to assistive technology.

---

### T-R11.8 — Privacy notice and status pages
**Depends on:** T-R11.4b, T-R11.12a
**Touches:** `web/src/features/landing/pages/PrivacyPage.tsx` (new), `web/src/features/landing/components/LandingLayout.tsx` (new, the Landing's header and footer as a layout), `web/src/app/pages/StatusPage.tsx` (new), `web/src/app/router.tsx`, `web/src/lib/i18n/locales/{vi,en}/{landing,common}.json`, `web/tests/units/landing/privacy.test.tsx`, `web/tests/units/errors/status.test.tsx` (new)
**Size:** S
**Done when:**
- [ ] `/privacy`: public, lazy (the landing chunk), on both hosts, inside `LandingLayout`, a 720px
      column, printable. Version `2026-11` and its date are shown. Vi is written first; Thuong
      reviews the text (O-R11.1). It covers:
      - who is responsible (the organisation's name, address and email from `VITE_ORG_NAME`,
        `VITE_ORG_ADDRESS` and `VITE_ORG_EMAIL`)
      - what the form collects, and why: a call back about courses and a placement test
      - the legal basis: consent, under Decree 13/2023/ND-CP
      - who handles it: the centre's advisers and admins, and the processors (the server in Ho Chi
        Minh City, Cloudflare, Resend), with where they store it
      - retention: 12 months, then automatic deletion
      - rights: to access, correct or delete, and to withdraw consent, through the contact email
      - that nothing is collected about a child
- [ ] `/status`: public, on `SystemFrame`, reading `GET /public/status` on mount and on "Check
      again":
      - `maintenance: null` shows "All systems normal" (`circle-check`, success)
      - a scheduled window shows its times and "Tests that close during the update are extended."
      - an active window shows R1's maintenance content
      - an error shows "We couldn't check the status." with retry

      It is the only page reachable from the Landing that calls the API, and only when visited.
- [ ] Unit tests: the version shown; the org lines hidden when unset; each status branch.

---

### T-R11.9 — Admin: consultation requests
**Depends on:** T-R11.6, R5's `AdminLayout`
**Touches:** `web/src/features/leads/` (new: `pages/admin/LeadsPage.tsx`, `components/{LeadSheet,LeadStatusBadge}.tsx`, `api.ts`), R5's admin nav definition, `web/src/app/router.tsx`, R5's Organization settings form, `web/src/lib/i18n/locales/{vi,en}/admin.json`, `web/tests/units/leads/` (new)
**Reuses:** R5's Users table, card list, user sheet and badges; `DataTable`, `Pager`, `SearchInput`, `ConfirmDialog`
**Size:** M
**Done when:**
- [ ] Route `/admin/leads`, lazy. The People group gains "Consultation requests"
      (`phone-incoming`) with `system.leads`, and a warning-soft badge counting new requests. The
      nav test passes.
- [ ] "Consultation requests" / "People who asked us to call them back." Tabs New, Contacted,
      Closed and All, and a search.
- [ ] Columns: Name, Phone (a `tel:` link), Interested in (chips), For, Best time, Received
      (relative, exact on hover), Status. Below 560 it becomes a card list.
- [ ] A row opens a sheet with every field, the consent version and time, Status (New | Contacted
      | Closed), Note, and Save. Delete confirms "Delete this request? Use this when the person
      asks us to remove their details."
- [ ] Organization settings gains "New consultation requests go to" (up to five addresses), with
      the hint "They get an email without the phone number, and a link to this page."
- [ ] States (DG-83): skeleton; "No consultation requests yet."; error with retry.
- [ ] Built from deck parts and listed for DG-57 sign-off. Compared with the Admin Users patterns
      at the five widths, light and dark. Keys vi first and listed.
- [ ] Unit tests: tabs and search in the URL, the badge, the sheet's save, the delete confirm, the
      recipients field's cap.

---

### T-R11.10 — Rate-limit suite and the public leak review (T-5.2)
**Depends on:** T-R11.6
**Touches:** `server/tests/ratelimit_flow_test.go` (new, build tag `e2e`), `server/tests/harness_test.go`, `server/internal/platform/ratelimit/tests/limiter_test.go`, `server/internal/core/router/tests/public_routes_test.go`, [`docs/plan/50-nfr-registry.md`](Plan-50-NFR-Registry), [`docs/plan/15-phase-5.md`](Plan-15-Phase-5)
**Size:** M
**Done when:**
- [x] The suite reads `api/openapi.yaml` and walks every open operation and every operation in
      `RateLimits()`: the credential-minting ones (resets, bulk reset, user creation and import,
      the docs session) and the heavy reads (R9's gradebook export). From one client IP (sent in
      `CLIENT_IP_HEADER`, as production does), it drives each past each window and asserts 429,
      with `Retry-After` between 1 and the window, and admission again after the window (a fake
      clock).
- [x] Keyed limits:
      - per join code across several IPs (`/join/preview`, Google join, the in-app join)
      - per email on login
      - R2's NAT budget: 30 students joining one class from one IP all succeed, while probing
        other codes from that IP is limited
- [x] An open operation missing from the registry fails the suite, beside the startup assertion.
- [x] The limiter's memory is bounded: 50,000 distinct IPs leave the LRU at its capacity (unit
      test).
- [x] The leak review of every public response body is recorded in the PR:
      - `/join/preview`: class name, teacher display name, schedule and room, never counts (R8)
      - the join failure modes cannot be told apart
      - login has one failure shape
      - refresh has its documented codes
      - `/public/status` holds only the maintenance window
      - R5's set-password: a used, expired or unknown token look the same
      - `/public/leads` answers a constant 202
- [x] NFR-S05 and NFR-S06 flip to ✅. [`15-phase-5.md`](Plan-15-Phase-5) marks T-5.2 as done in R11.

**As built** (Quizzivy/api#198, 2026-12-23).

- The suite is `server/internal/core/router/tests/ratelimit_walk_test.go`, in the unit tier and not an
  end-to-end file: the limiter sits before every handler, so no database is needed and every pull
  request runs it. It walks the two registries, which other tests hold to the contract, and moves a
  clock through `Deps.RateLimitClock`: 137 windows in about six seconds.
- It found that `Retry-After` was rounded down, so a client that waited as long as it was told to was
  refused once more, in 112 of them. It is rounded up.
- The leak review is a file, `testdata/public_responses.golden`: every status, header and field of the
  thirteen open operations. What each tells a stranger is in the pull request.
- The five email and token buckets were already covered (`login_failures_test.go`,
  `set_password_limits_test.go`).

---

### T-R11.11 — Accessibility pass (T-5.3)
**Depends on:** every screen task of R1–R11
**Touches:** `web/package.json` (dev dependency `@axe-core/playwright`; reason: an automated WCAG scan of built routes in CI; nothing ships to users), `web/tests/e2e/{a11y,keyboard}.spec.ts` (new), `web/src/**` (fixes), [`docs/plan/50-nfr-registry.md`](Plan-50-NFR-Registry), [`docs/plan/15-phase-5.md`](Plan-15-Phase-5)
**Size:** L
**Done when:**
- [x] `a11y.spec.ts` (stubbed, chromium) runs axe with the WCAG 2.2 A and AA rules and fails on
      serious or critical findings. Routes:
      - the Landing (vi and en, light and dark, 360 and 1280), `/privacy`, `/status`
      - `/login`, `/join/:code`, `/change-password`, and the 404, 403, error and maintenance pages
      - `/app`, `/app/classes`, `/app/learn`, the flashcards session, `/app/grades`, the intro, the
        engine, the result
      - `/teacher`, the wizard, `/teacher/grading`, the builder, `/teacher/gradebook`, a course
        and a word list
      - `/admin`, `/admin/users`, `/admin/roles`, `/admin/leads`
- [x] `keyboard.spec.ts` covers:
      - a full attempt by keyboard: answers, the audio player, fill-in blanks, flag, review,
        submit
      - a flashcards session (Space, then 1–4)
      - the Landing's menu, tabs, FAQ and form
      - moving through the gradebook's cells with their tooltips on focus
- [x] A visible focus ring on every interactive element (R1's `--focus`, DG-30); icon-only buttons
      labelled; decorative icons `aria-hidden`; colour never the only signal (bands, status chips,
      flags, bars).
- [x] Reduced motion is honoured by the marquee, the live dot, the flip card, smooth scrolling and
      the drawer.
- [x] Lighthouse accessibility of 95 or more, recorded in the PR (a manual run), on `/`, `/login`,
      `/join/:code`, `/app`, the engine, the result, `/teacher` and `/admin`.
- [x] Small fixes land in this task. Larger ones become issues, and any serious or critical finding
      blocks the release.
- [x] [`15-phase-5.md`](Plan-15-Phase-5) marks T-5.3 as done in R11, and the NFR accessibility entries are updated.

**As built** (Quizzivy/web#278 and the pull request after it, 2026-12-23).

- The consoles' pages are scanned in `a11y.live.spec.ts`, over the development seed, and not
  stubbed: the claim is about pages with a centre's data in them. `a11y.spec.ts` keeps the pages a
  stranger opens, the engine, a result and the system pages. Every finding fails, whatever its
  weight, in both themes. A student's pages, the front door and the engine are scanned at 390 and
  1280.
- What the scan found and was fixed: names that left out what the control shows (the title of a test
  or a lesson, the account row, a unit's grip, a gradebook column, a shared card, EN and VI), a
  session's time in the calendar at a contrast of 4.01, and page dots 12 px wide.
- One rule is read with a judgement of our own, `label-content-name-mismatch`: a portrait's initials,
  a shortcut's key caps and a figure such as "4 · 3/8" are not words anyone says to press a button
  (`tests/e2e/support/axe.ts`).
- `keyboard.spec.ts` never clicks, and `tabTo` fails on a stop that looks the same with the focus as
  without it. The Landing has no tabs since it was built (above), so there are none to walk.
- Reduced motion: no animation goes on for ever, on the Landing or on a page still loading.
- Lighthouse 13.9.1, accessibility, phone view, 2026-12-23: 100 on the Landing, the notice,
  `/login`, `/join/:code`, a student's home, Learn, Grades, the engine, a result, `/teacher` and
  `/admin`.
- Not covered by any of this: a person using a screen reader, and Safari (Quizzivy/web#269).

---

### T-R11.12a — Locale files per surface
**Depends on:** —
**Touches:** `web/src/lib/i18n/locales/{vi,en}.json` → `web/src/lib/i18n/locales/{vi,en}/{common,auth,landing,student,teacher,admin}.json`, `web/src/lib/i18n/{index.ts,loadSurface.ts (new)}`, `web/src/app/router.tsx` (each tree's loader), `web/tests/support/setup.ts`, `web/tests/support/locales.ts` (new), `web/tests/units/i18n/parity.test.ts`, `web/tests/units/i18n/surfaces.test.ts` (new), `web/tests/units/imports/i18n.test.ts`, `web/tests/units/question-bank/structure-validation.test.ts`, `server/internal/modules/audit/domain/tests/catalog_test.go`
**Size:** M
**Done when:**
- [x] Two commits. First the file split, by top-level key, mechanical and nothing else. Then the
      loader.
- [x] Every direct reader of `locales/{vi,en}.json` moves in the split commit, so `pnpm typecheck`,
      `pnpm test:unit` and the Go unit tests stay green:
      - `web/tests/support/locales.ts` merges one language's surface files into one object
      - `imports/i18n.test.ts` and `question-bank/structure-validation.test.ts` import that helper
        instead of `@/lib/i18n/locales/{vi,en}.json`
      - R5's `catalog_test.go` reads `audit.action.*` from `locales/{vi,en}/admin.json`; the
        `audit` tree belongs to the `admin` surface
      - a grep in the PR finds no other import or path naming `locales/vi.json` or `en.json`
- [x] `common` is imported by `index.ts`. `loadSurface(surface)` fetches the active language's file
      and merges it with `addResourceBundle(lng, "translation", data, true, true)`. Each tree's
      `lazy` awaits its surface before rendering: auth, landing, student (with `FocusLayout`),
      teacher and admin. Switching language loads the other language's already-loaded surfaces
      first, then switches.
- [x] `surfaces.test.ts` maps every literal `t("…")` key under `src/features/**`, `src/layouts/**`
      and `src/app/**` to the surface of the tree that renders it, and fails when the key is in
      neither that surface nor `common`. A feature shared by two trees uses `common`.
- [x] The parity test runs per surface. The test setup loads every surface, so copy-pinned tests
      are untouched.
- [x] Measured before and after: the entry chunk's size, in the PR.

**As built (Quizzivy/web#109, 2026-11-15):**
- **By key, not by namespace.** Which surface a key is in was read from the build's module graph:
  the modules each tree's pages reach, and the keys they name. A key the entry renders, or two
  audiences do, is in `common`; a key only the teacher and the Admin console render is in
  `teacher`, which `/admin` loads with `admin`. By top-level namespace the student's strings
  would have been 28.2 KB gzip, since the student renders a few keys of most namespaces; by key
  they are 11.5 KB. A namespace can be in two files; i18next merges them.
- **No `landing` file**: the landing site has its own strings and build (O-R11.6).
- **`loadSurface` is in `lib/i18n/index.ts`**, beside the language switch whose state it shares.
  It loads Vietnamese, every language's fallback, and the language on screen or being switched
  to; an English file that fails leaves Vietnamese showing. A language counts as loaded when
  every file it needs is: grading's messages add an English bundle when the grading code loads,
  which had made a later switch to English apply with the rest of the screen in Vietnamese.
- **The surfaces test is `tests/integration/i18n-surfaces.test.ts`**, since it needs a build; it
  reads keys from every module a tree reaches, `src/components/**` and `src/lib/**` included,
  and the router's crumbs. `tests/units/app/route-surfaces.test.ts` checks what each tree's first
  route waits for.
- **`catalog_test.go` is not touched**: since the split of the repositories (D-082) it does not
  read the web's files. The web's `audit/action-catalog.test.ts` compares `audit.action.*` with
  the SDK's catalogue and reads the merged strings from `tests/support/locales.ts`.
- **Measured** (vite build, gzip, 2026-11-16, `develop` with Quizzivy/web#120 → this branch): the
  entry chunk itself 118,622 → 118,697 bytes (the strings were in the `i18n` chunk it imports); the
  entry and its static imports 279,582 → 209,241; `/login` 301,348 → 232,370; the take-test screen
  384,055 → 318,353; `/teacher` 355,893 → 337,267; `/admin` 366,726 → 365,271.

---

### T-R11.12b — Bundle budgets (T-5.4)
**Depends on:** T-R11.12a, T-R11.4b
**Touches:** `web/tests/integration/bundle-budget.test.ts` (new), `web/bundle-budgets.json` (new), `web/tests/integration/router-chunks.test.ts`, `web/vite.config.ts` (only if a split is needed), [`docs/plan/50-nfr-registry.md`](Plan-50-NFR-Registry), [`docs/plan/15-phase-5.md`](Plan-15-Phase-5)
**Size:** M
**Done when:**
- [x] The test builds once, as `router-chunks.test.ts` does, and sums the gzip size of the entry
      and the statically reachable chunks for each route: `/` (the Landing), `/login`,
      `/join/:code`, `/app`, the engine, the flashcards session, `/teacher`, the builder and
      `/admin`.
- [x] Budgets are the R11 measurement plus 10%, in `bundle-budgets.json`. The Landing is capped at
      200 KB gzip whatever the measurement. A regression fails the build. Raising a budget is a
      reviewed diff of the file, with its reason.
- [x] The Landing preloads at most two font files (Be Vietnam Pro 400, latin and vietnamese
      subsets). R1's "no Google Fonts URL in `dist/`" test stays.
- [x] `router-chunks.test.ts` keeps its assertions: the anonymous graph has no console, rich-editor
      or `@dnd-kit` module; the student graph has no teacher or admin module; `@dnd-kit` is only in
      the builder and course-outline graphs.
- [x] The engine is measured once under a throttled mobile profile (Playwright over CDP: 4× CPU,
      "Fast 3G"). Time to interactive is recorded in the PR; it does not gate.
- [x] NFR-E05 and NFR-E06 flip to ✅. [`15-phase-5.md`](Plan-15-Phase-5) marks T-5.4 as done in R11.

**As built** (Quizzivy/web#277, 2026-12-23).

- `bundle-budgets.json` names the routes as the app has them since the two hosts: a student's home is
  `/` on `my.`, and the engine `/attempts/:attemptId`. The Landing's line is checked by its own test,
  since it is a build of its own.
- Measured, gzip: the Landing 153 KB, `/login` 244, `/join/:code` 235, a student's home 310, the
  engine 341, flashcards 303, `/teacher` 373, the builder 755, `/admin` 399.
- The engine on a slow phone (a GitHub runner, CPU slowed four times, "Fast 3G", empty cache, API
  stubbed, median of five): the first question on the screen after 5.5 s, an answer marked after 5.6 s.
  Without slowing, 0.35 s.
- `router-chunks.test.ts` is untouched; what the student's and the stranger's pages may not load is in
  the new test.

---

### T-R11.13 — Native Vietnamese review (T-5.8, language half)
**Depends on:** T-R11.12a, every copy-bearing task of R11
**Touches:** `web/scripts/i18n-review-sheet.mjs` (new), `web/src/lib/i18n/locales/vi/*.json`, R5's and R7's vi email templates, the tests that pin changed strings, [`docs/plan/15-phase-5.md`](Plan-15-Phase-5)
**Size:** M
**Done when:**
- [x] The script exports every key as CSV (surface, key, vi, en, and the files that use it, from a
      scan). Cells are formula-escaped with the same rule as the product's exports.
- [x] A native speaker (Thuong, or someone he names) reviews the sheet. Priority:
      - join, the integrity dialogs (D8's tone), the test intro and the result
      - the Landing, the consent text and the privacy notice
      - the email templates
      - flashcards and courses
      - the Admin console's permission labels
- [x] The changes land in one copy-only PR, with no behaviour. Tests that pin a changed vi string
      change in the same PR.
- [x] The glossary terms (DG-20) are used consistently. The priority screens are checked at 360 and
      768 with the reviewed strings: nothing clips, and no label has a fixed width (DG-21).
- [x] vi and en have the same keys, and no user-facing string is English-only (the lint rule and
      the parity test).
- [x] [`15-phase-5.md`](Plan-15-Phase-5) marks T-5.8's language half as done in R11.

**As built** (2026-12-23). Claude read the 1,217 strings of the priority list and the API's 18
Vietnamese email templates, and suggested changes; the owner, a native speaker, approved every one
on Quizzivy/web#265. The rest of the sheet, about 5,400 strings of the student's other pages and of
the teacher's and the Admin's, was not read one by one: only the wordings below were applied to it.

- **In three PRs, not one.** Quizzivy/web#282: 48 strings of the test, the result, joining, signing
  in and quizzivy.com. Quizzivy/web#283: 70 strings of flashcards, courses, the roles, two
  notifications and the wordings below. Quizzivy/api#199: three email strings.
- **One word for publishing:** "phát hành", never "xuất bản", in the app and in the server's error
  messages.
- **The audit log is "Nhật ký hoạt động".** "Nhật ký kiểm tra" read as the log of a test.
- **One spelling:** the tone mark goes on the last vowel ("xoá", "khoá", "huỷ", "tuỳ", "hoá").
- quizzivy.com now differs in seven strings from its drawings in
  `docs/design/deck/proposals` of the web repository.

---

### T-R11.14 — Docs and the v1.0 reconciliation
**Depends on:** every other R11 task
**Touches:** [`docs/quizzivy-spec-v0.3.md`](Spec-v0-3), [`AGENTS.md`](Agent-Working-Rules), `README.md`, `docs/plan/{00-overview,15-phase-5,30-risks,40-open-items,50-nfr-registry,70-redesign-overview,81-r11,82-after-v1}.md`, `docs/team/{environment,verification}.md`
**Size:** M
**Done when:**
- [x] Spec: every section reads as the product runs, the four addresses, `/public/leads` and its limits,
      the Landing's pages and type sizes, `leads` and its operations, §16 as shipped; the version is
      1.0 and no "Availability: R<k>" line is left. The two origins, `VITE_LANDING_HOST`,
      `VITE_PUBLIC_ORIGIN` and the hint cookie of the plan were never built, so the spec names none.
- [x] AGENTS.md: the "Redesign in progress" note is gone; the thirteen open operations, the landing
      site's facts, the repository map, the strings by surface and R11's test suites are there. There
      is no `live-apex` suite.
- [x] [`15-phase-5.md`](Plan-15-Phase-5) is marked superseded, with where each task went.
- [x] [`30-risks.md`](Plan-30-Risks): R-06's residual names the web hosts; R-07 records the re-run against production;
      the lesson gate, which shared the number R-13 with the password hashing, is R-14. PR-1 to PR-10
      have their final state in [`70-redesign-overview.md`](Plan-70-Redesign-Overview) §9.
- [x] [`40-open-items.md`](Plan-40-Open-Items) opens with "State at v1.0": every item is decided, built as its default, or
      with the task that carries it.
- [x] [`50-nfr-registry.md`](Plan-50-NFR-Registry) is reconciled and recounted: 86 of 94 met, six partly, two that no longer
      apply. NFR-P04 names the consultation request's phone number, its consent and the twelve months.
- [x] [`70-redesign-overview.md`](Plan-70-Redesign-Overview): D10, D16 and D18 say what was built, §9 and §10 how each ended, and the
      train is marked complete. Class staff (D14) is T-V12.8 (Quizzivy/api#201), and v1.0 hides the
      Assistant.
- [x] `README.md` names the four addresses.

**As built** (2026-12-24, Quizzivy/docs#85).

- The spec was compared with the contract by script, all 302 operations against §15 and every route
  against §8 and §9, and its other sections were read beside the code. What was found is in the spec's
  changelog.
- [`20-data-model.md`](Plan-20-Data-Model) and `docs/setup/{dns,email}.md` were on this task's list. The first is current to
  `00205`; the others live in Quizzivy/api, where R11's own tasks kept them.
- The deck's manifest and its check were dropped on 2026-11-17 (Quizzivy/web 4be1985f), and the rules,
  the register and the team's files still asked for them. They no longer do.
- Three things the deck draws are in neither v1.0 nor a task: importing questions into the bank, the
  import's gated controls, and showing a suppressed address. D1 makes each an exception for Thuong to
  grant ([`40-open-items.md`](Plan-40-Open-Items)).

---

### T-R11.15 — Browser verification and the v1.0 sweep
**Depends on:** T-R11.4a … T-R11.9
**Touches:** `seed/17-dev-leads.sql` (new, development only)
**Size:** M
**Done when:**
- [x] The Landing is compared with `design-deck` on 5175 at 360, 720, 768, 960, 1024, 1280 and
      1440, in light and dark and in vi and en: the header at both breakpoints, the hero's
      two-column switch, the mocks, the bands, the FAQ and the footer grid. Sizes are measured
      with `getBoundingClientRect`.
- [x] `/privacy`, `/status` and `/admin/leads` are checked at the five widths, light and dark,
      against the deck parts they are built from.
- [x] The v1.0 sweep: every route of every console at 360 and 1280, in light, with seeded data. It
      checks for horizontal scroll, clipping, and the loading, empty and error states. Findings
      are fixed in their task's branch or filed as issues, and a serious one blocks the release.
- [x] The dev server is confirmed fresh. Vite and the API are stopped afterwards.

**As built** (2026-12-24, Quizzivy/web#290, Quizzivy/api#200).

- The Landing's comparison was made when it was built (above). This sweep opened it again in
  Vietnamese at 360, 768, 1024, 1280 and 1440, light and dark: nothing scrolls sideways.
- `/admin/leads`, `/privacy` and `/status` were read by eye at the five widths, light and dark, not
  measured again against the deck. `/admin/leads` has a development seed, `seed/17-dev-leads.sql`.
- Every route of the three consoles and the sign-in and join pages were opened from a production
  build on the real API: with the seeds, with the reads held, with the reads failing, and with an
  account that has nothing. No page scrolls sideways, none is blank while it loads, and each says what
  failed with a way to retry. Nothing found stops the release.
- Fixed there: cut buttons and headings at 360, tab titles and level-one headings, a conversation that
  failed to load and still named a size, a decimal comma in the points box, the year of a far close.
- T-R10.8b's names for a course's test (course and lesson in the assignments list, timing and window
  locked in Settings) had been built in the server only. They are in the web since this task.
- Left as issues: Quizzivy/web#284 to Quizzivy/web#289, and Quizzivy/sdk#70 for the activity log's word
  for a test. None is part of v1.0 unless the owner says so.

---

### T-R11.16 to T-R11.23 — Eight changes from the design review
**Depends on:** T-R11.15
**Touches:** `Quizzivy/web` only: no operation, no migration, no setting
**Size:** L

A review of every screen before 1.0 (Quizzivy/web#291) proposed sixteen changes, drawn and explained in
`docs/design/deck/proposals/V1 UX Review.dc.html` in the web repository. Thuong chose eight on
2026-12-24 ("Làm cả tám"); the others wait for after 1.0. Each issue holds its own done-when list.

| Task | Issue | What changes |
|---|---|---|
| T-R11.16 | Quizzivy/web#293 | Offline, a page not opened before said that Quizzivy had been updated. It says that it could not be loaded, and opens by itself once back online. The update card needs another build in `/version.json`. |
| T-R11.17 | Quizzivy/web#294 | The destination is lit as soon as it is pressed, a thin line runs while its code is on the way, the code is fetched when a link is pointed at, and Back returns to the place in a list. |
| T-R11.18 | Quizzivy/web#295 | A page that opens one thing by its address says so inside the app when it is not there, with no retry. |
| T-R11.19 | Quizzivy/web#296 | A new test has "Phần 1" and four ways to begin, and is deleted when it is left untouched. |
| T-R11.20 | Quizzivy/web#297 | One card grades an answer in the queue and on the paper's page, and a digit is always the score. |
| T-R11.21 | Quizzivy/web#298 | The student's Home starts with today's classes and closing tests. The teacher's Home and the sidebar count the sessions with no register. |
| T-R11.22 | Quizzivy/web#299 | A class's page links to its next session, gradebook, announcements and report. |
| T-R11.23 | Quizzivy/web#300 | Six gaps in signing in and joining a class. |

**Settled while building**
- The missed registers are the sessions of the days before today, exactly what Attendance lists under
  "Cần điểm danh". Past one page of twenty the count is the server's, which has today's started
  sessions in it too.
- A class's next session is looked for twelve weeks ahead, in two reads, because `getCalendar` takes at
  most 42 days.
- On the student's Home the paper in progress keeps its own card, above "Hôm nay", and is not repeated in
  it; a test in "Hôm nay" is not repeated under Coming up. The page waits for the week's first answer, so
  nothing moves under the reader.
- The queue saves a chosen score at once and the paper's page when the teacher goes on: that page also
  opens papers that are graded already. The AI's score box stays in the queue only.
- "Thử lại" after a failed join joins again only when the same request may now go through. A code the
  server refused goes back to the form.

---

## Release checklist

Rewritten on 2026-12-24 for what v1.0.0 is. Against v0.17.0 in production it changes no operation of the
contract, adds no migration and needs no new setting on the server: the API gains its tests, the
`Retry-After` that is rounded up and Vietnamese wording; the web gains the rest.

- [x] Every task is ticked on `work/redesign-r11`, which goes into `develop` in api, web and docs.
      `develop` holds nothing the work branches lack, or they are verified again after it is merged.
      (Quizzivy/docs#86 has the list; Quizzivy/api#202, web#305 and docs#100.)
- [x] CI is green on each release pull request: **CI result** in api and web, and the docs' own.
      (Quizzivy/api#203 and web#306.)
- [x] By hand on the release's code, because no pull request runs them: the Slow tail
      (`pnpm e2e:slow`, web run 51534098373) and the perf job ("Query review at volume", api run
      51534573254).
- [x] The five canaries pass, and their files are untouched against v0.17.0.
- [x] Security: the isolation suite and the escalation tests pass; E2E 9 passes with its key list
      unchanged; `theOpenThirteen` is as in v0.17.0, and `public_responses.golden` names those thirteen.
- [x] SDK: `api/sdk-version` and the web's `@quizzivy/sdk` stay at 0.17.0, so there is no sdk release.
- [x] Before the deploy, read only (2026-12-24, 14:19 to 14:22):
      - no assignment is open and no attempt is running (outside class hours)
      - `RETENTION_SWEEP_ENABLED` is `true` in the box's configuration and last night's sweep applied:
        without it, D18's twelve months for consultation requests never end
      - the web's variables `VITE_ORG_NAME`, `VITE_ORG_FRONT_DESK_PHONE`, `VITE_ORG_FRONT_DESK_HOURS`,
        `VITE_ORG_EMAIL` and `VITE_ORG_ADDRESS` still hold the centre's details
      - Organization settings name who receives consultation requests
- [x] Deploy, on Thuong's word: `release/1.0.0` → `main` in api, then in web. The web's own "Read the
      sites back" step proves each host serves the new build, the app's hosts are kept out of search,
      and the Landing has its page and its share picture. (2026-12-24: api `28e1b020`, web `18c8b01c`.
      The web needed two re-runs and no change: a unit test passed its 5 s limit on `main`,
      Quizzivy/web#307, and the read-back asked while Cloudflare was still switching, Quizzivy/web#308.)
- [x] Smoke, read only:
      - `/healthz` and `/livez`; the preflights of R-07 ([`30-risks.md`](Plan-30-Risks))
      - on `portal.` and `my.`, in the sessions Thuong was already signed in to: the teacher's
        dashboard, Grading and a class; Admin's Overview and Consultation requests; the student's Home,
        Classes, Tuần này and Grades at 375 px, none wider than the screen
      - `quizzivy.com`, `/privacy` and `/status`; opening the Landing asks the API for nothing
- [x] Smoke that signs Thuong out or writes to production, on his word of 2026-12-24:
      - signed out in one `portal.` tab: the other said so after 0.1 s and stood at the sign-in page
        after 0.5 s (Quizzivy/web#4); an inside page then asks to sign in, and `my.` stayed signed in
      - one consultation request sent from `quizzivy.com`: in the Admin's list with every answer, both
        emails delivered within seconds, then deleted, which the activity log holds
- [x] Sign in on v1.0.0: Thuong signed in to `portal.` with Google on 2026-12-24 and came back to the page
      that had asked for it. Signing in with a password was not tried on this version.
- [x] Back-merge into `develop`, and tag `v1.0.0` in api, web and docs.
- [x] Release notes, vi first: Quizzivy 1.0; the wording that changed ("phát hành", "Nhật ký hoạt
      động"); signing out signs out every tab; screens that fit a phone better; what was measured for
      speed and accessibility; the eight changes of T-R11.16 to T-R11.23, the grading keys first, because a
      digit now means the score everywhere; what comes next (the pilot).

## Open items

- **O-R11.1 to O-R11.7** are in [40-open-items.md](Plan-40-Open-Items), "Phase R — R11's open items",
  moved there by T-R11.14 with the task after v1.0 that takes each.
- **DG-100.** The mobile menu, the vi default, the SEO text and the Status target are built from
  the interim rules and listed for sign-off. Testimonials depart from the interim, as decided
  above.
- **DG-101.** The form's submitting, error and 429 states are extrapolated.
- **DG-06.** The consent checkbox, its wording and the privacy page are drawn by us from deck parts.
- **DG-57.** The Admin consultation list and the recipients field are built from the Users page's
  parts.
- **DG-02.** The Landing's invalid-code hint is extrapolated. The placeholder uses the §6
  alphabet.


---
<sub>Generated from [`docs/plan/81-r11.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/81-r11.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
