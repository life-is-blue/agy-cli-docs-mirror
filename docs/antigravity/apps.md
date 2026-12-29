# Deploy and host apps

Available on: Antigravity App, Antigravity Mobile, Antigravity CLI, Web

Turn a prompt into a live web app with HTTPS, saved data, and Google Sign-In—no server setup required. **Antigravity Apps** deploys web apps, sites, and APIs from [Remote Agents](/docs/remote-agents) with up to **10 no-cost live apps** (no credit card) on eligible Google AI Pro and Ultra accounts.

## Booking portal

![Linden Rehearsal music studio room booking app showing a daily four-room hourly schedule grid color-coded in spruce, cobalt, ochre, and vermilion with privacy-safe Booked slots (no customer names shown while signed out), inline date, size, and gear filters, hatched maintenance blocks, a selected two-hour Room B slot, a reservation panel with an editorial Room B studio photo, a checked Zildjian cymbal add-on totaling $96, a Reserve Room B button, and a Sign in with Google button in the header](/assets/image/docs/apps/apps-example-booking.webp)

_Built and refined in Remote Agents from the booking prompt in [Example prompts](#example-prompts)._

## Browser game

_Built in Remote Agents from the orbital slingshot prompt in [Example prompts](#example-prompts)._

Instead of stopping at a static preview, you can publish multi-user apps that stay online and save changes across visits:

*   **Small-business tools**: A room, class, or appointment booking portal with an owner schedule view, a quote and invoice builder, or an order and inventory tracker.
*   **Team and community hubs**: A customer feedback and roadmap board with upvotes, a volunteer shift sign-up sheet, or a neighborhood guide with an interactive map.
*   **Shared apps for friends and family**: A group trip planner with a shared itinerary and split expenses, an event RSVP site, or a family recipe box.
*   **Sites, APIs, and interactive fun**: A personal portfolio, a REST API in Node.js, Python, or Go, or an animated browser game with a shared leaderboard.

Describe what you want to build, and Antigravity handles the Google Cloud setup in chat: hosting (Google Cloud Run), a custom `.cloud.run` address, a persistent database with scoped access rules (Cloud Firestore), and Google Sign-In (Firebase Authentication). If an app outgrows **Google Cloud Starter Tier**, you can upgrade in place without redeploying.

Availability

*   **Where it works**: Available in [Remote Agents](/docs/remote-agents) across the **Antigravity App** (switch the runtime selector from **This Computer** to **Remote**), the **web** ([antigravity.google.com](https://antigravity.google.com)), [Antigravity Mobile](/docs/mobile/overview) (Android, iOS, and iPadOS), and **Antigravity CLI** (`agy --remote-agent`). Not available in local sessions.
*   **Eligible accounts**: Requires a personal Google Account on **Google AI Pro** or **Google AI Ultra** (not available on Free plans, Google AI Plus, or work or school accounts). Connect Google Cloud with the same personal Google Account signed in to Antigravity.
*   **Starter Tier fallback**: No-cost **Google Cloud Starter Tier** availability depends on account and regional eligibility (see [Google Cloud Starter Tier eligibility](https://docs.cloud.google.com/docs/starter-tier#eligibility)). If your account isn’t eligible for Starter Tier, you can still deploy using your own standard Google Cloud project with billing enabled.

## Getting started

No manual plugin install is required. When you ask Antigravity to build and publish a web app in a Remote Agents conversation, the agent prompts you to connect Google Cloud before writing code.

To build and deploy your first app, do the following:

1.  Start a [Remote Agents](/docs/remote-agents#start-in-the-app-mobile-app-or-cli) conversation. In the **Antigravity App**, switch **This Computer** to **Remote**; in the CLI, run `agy --remote-agent`.
2.  Ask Antigravity to build and deploy your app, or start from an [example prompt](#example-prompts).
3.  When prompted, connect **Google Cloud: Antigravity Apps** with the same personal Google Account signed in to Antigravity:
    *   **Antigravity App and web**: Click **Add** (or **Sign in**) on the in-chat card.
    *   **Antigravity Mobile**: Tap **Connect** on the in-chat card, or open **Settings** > **Manage plugins** (Android) or **Settings** > **Plugins** (iOS and iPadOS).
    *   **Antigravity CLI**: Run `/plugin` and sign in to **Google Cloud: Antigravity Apps**.
4.  If the agent doesn’t continue automatically, send a follow-up message in the same conversation.
5.  If prompted, accept the Terms of Service and confirm your project in chat (eligible accounts get a no-cost Starter Tier project automatically).
6.  Open the returned HTTPS URL to view your live app.

Where available in the **Antigravity App** or on [antigravity.google.com](https://antigravity.google.com), you can also connect ahead of time by opening **Apps** in the right side panel and clicking **Connect Google Cloud**:

![The Apps sidecar onboarding card prompting you to connect Google Cloud for instant HTTPS URLs, Cloud Run hosting, database, Sign-In, and up to 10 no-cost apps with no card required](/assets/image/docs/apps/apps-connect-google-cloud.png)

Deploying an app you built locally?

Push your local app to a GitHub repository (or upload the files as a **Resource** in a Remote Agents project in the Antigravity App or on the web) before deploying from Remote Agents.

## Example prompts

Pick a category and start from a standalone prompt in a new conversation. Click **Open in App** (then switch **This Computer** to **Remote** before sending), or open the dropdown arrow and choose **Web app** (on mobile, tap **Open in Web** directly) to launch straight into a [Remote Agents](/docs/remote-agents) session in your browser. Because `.cloud.run` subdomains are globally unique, Antigravity asks you to pick an available name before mapping one.

### Business

**Small-business booking portal**: Public schedule, Google Sign-In, saved bookings, and an owner view (previewed in the **Booking portal** tab).

```prompt
Build a room booking web app for an independent music rehearsal studio with a daily room-and-hour schedule grid, size and gear filters, and live slot availability, seeded with four realistic rooms and sample bookings.

Visual style:
- Crisp editorial studio app on a warm alabaster canvas (#F7F6F2) with elevated white hairline-bordered panels, a clean sans-serif font, tabular numerals, and tight 4-6px corners.
- Color-code each room column with a distinct mixing-console accent stripe and softly tinted booked blocks (deep spruce, signal cobalt, warm ochre, and studio vermilion), alongside warm-stone hatched maintenance blocks.
- Generate cohesive natural-light editorial photography for each room to display at the top of the reservation panel.
- Keep the layout compact and flat—no hero banner, summary stat cards, or gradients.

Layout:
- Open straight into a single-row navigation bar (four-bar geometric logo mark, plain text links, and a single Sign in with Google button) and a compact date stepper with inline filters.
- Use a two-column split with the room timetable on the left and a selected-slot reservation panel on the right showing the room photo, duration, optional backline add-ons, itemized total, and a primary Reserve button—all visible above the fold.

Auth, data, and deployment:
- Let visitors browse availability without signing in, showing only "Booked" and the time range for other customers' slots (no names, emails, or add-ons), and prompt them to sign in with Google when reserving or canceling their own slots.
- Give my Google Account as the studio owner a schedule view with full customer names (seeded with ordinary names) and booking details to manage reservations and block out maintenance hours, backed by Cloud Firestore with scoped security rules.
- Deploy it live to Google Cloud Run and suggest a custom .cloud.run domain to map.
```

**Quote and invoice builder**: No sign-in or database required—the fastest way to publish a first app.

```prompt
Build an interactive quote and invoice builder for freelancers with editable line items, quantities, tax and discount controls, a live formatted preview, and a print-ready layout, with no sign-in or database required. Deploy it live to Google Cloud Run and share the HTTPS URL.
```

### Teams and groups

**Customer feedback and roadmap board**: Public browsing, once-per-user upvotes, and owner-managed status columns.

```prompt
Build a public customer feedback and roadmap board where visitors can browse and filter feature requests, sign in with Google to submit ideas and upvote items once per user, and let the board owner (my Google Account) move requests across Planned, In progress, and Shipped. Store data in Cloud Firestore, deploy it live to Google Cloud Run, and suggest a custom .cloud.run domain to map.
```

**Shared group trip planner**: Email-invited members, a shared itinerary, a packing list, and split expenses.

```prompt
Build a collaborative group trip planner where I can create a trip and invite friends by Google Account email. After signing in with Google, invited trip members can join, add stops to a day-by-day itinerary, check off a shared packing list, and log and split expenses with calculated running balances. Save data in Cloud Firestore scoped to signed-in trip members, deploy it live to Google Cloud Run, and suggest a custom .cloud.run domain to map.
```

### Just for fun

**Orbital slingshot game**: Play right away with a public leaderboard, or sign in with Google to save your best score per chart (previewed in the **Browser game** tab).

```prompt
Build a 3D-shaded orbital slingshot puzzle game on HTML5 WebGL2 (with a Canvas 2D overlay and fallback) called Driftline across six handcrafted, verified-solvable charts.

Visual style:
- Painterly aerospace illustration: a deep Prussian-indigo nebula with warm amber and dusty-rose dust lanes, subtle film grain, and spectral stars instead of a flat dark-slate neon look.
- Continuously spinning, procedurally textured 3D planets with directional sunlight, crescent terminators, and soft atmospheric rim scattering: an ocean-and-cloud world with scrolling clouds, a banded amber gas giant with tilted translucent multi-band rings and the planet's curved shadow sliced across them, a cratered moon, and a golden-ivory relativistic gravity well with a dark photon shadow, plus tumbling faceted 3D asteroids.

Gameplay and HUD:
- Drag back from a sunlit brass-and-ivory spacecraft probe to aim with a marching dotted trajectory preview curve, radial delta-v tension arc, and capture-lock reticle, leaving a tapered luminous golden flight ribbon with fading ion motes and a crisp golden ring burst on capture.
- Use an understated editorial HUD fitting 1440x900 with a single-row header (plain 01–06 chart tabs, mute and reset buttons, and Sign in with Google) and a narrow right-hand telemetry and public leaderboard rail seeded with ordinary display names (no email addresses).

Auth, data, and deployment:
- Let visitors play right away and view the public leaderboard without signing in, and sign in with Google to save their best score per chart in Cloud Firestore.
- Deploy it live to Google Cloud Run and suggest a custom .cloud.run domain to map.
```

## What’s included

Antigravity Apps provisions and manages your Google Cloud Run deployments end to end—covering no-cost Starter Tier hosting, live management from chat (or the **Apps** sidecar, where available), custom `.cloud.run` domains, and full-stack backends.

### Tier limits

Eligible personal accounts get one Google-managed **No-cost** Starter Tier project (shared across supported Google tools, with no fixed expiration and no credit card required), or you can deploy to any existing billed Google Cloud project:

| Capability | No-cost Starter Tier | Standard Google Cloud billing |
| --- | --- | --- |
| **Live apps (Cloud Run services)** | Up to **10 no-cost apps** per Starter Tier project (shared across supported Google tools such as Google AI Studio) | Standard Google Cloud project quotas |
| **Credit card required** | No (no-cost Starter Tier, no billing account needed) | Yes (linked Cloud Billing account) |
| **HTTPS URLs and `.cloud.run` domains** | Included | Included (plus third-party custom domains) |
| **Scaling and deployment** | Single supported region, scales to zero, 1 max instance per service, no startup CPU boost, direct upload of prebuilt files (`--no-build`) | Multi-region, full autoscaling, custom CPU/memory, and server-side container builds |
| **Starter Tier services** | Cloud Firestore, Firebase Auth (Google Sign-In), and Firebase SQL Connect (PostgreSQL) | Cloud Firestore, Firebase Auth, and all Google Cloud APIs (standard quotas) |
| **Connected services** | Google Maps Platform (Maps Demo Keys) and select Google Workspace APIs (not Starter Tier services; governed only by their own Terms of Service, with separate usage tiers for Google Workspace APIs) | Standard Google Maps Platform and Google Workspace APIs |

If your account isn’t eligible for Starter Tier—or when you need more than 10 apps, autoscaling, third-party domains, or additional Google Cloud APIs—use a standard Google Cloud project, or ask Antigravity in chat to upgrade your project (or click **Upgrade** in the **Apps** sidecar, where available) to link billing **in place** without redeploying. Linking a Cloud Billing account doesn’t automatically remove the Cloud Firestore daily quota cap (remove it by upgrading the database in the Firebase console; see [Add billing to get more Firestore quota](https://firebase.google.com/docs/ai-assistance/ai-studio-integration#add-billing)) or change Google Workspace APIs usage tiers or quotas. For supported services, eligibility rules, and upgrade details, see the [Google Cloud Starter Tier overview](https://docs.cloud.google.com/docs/starter-tier).

### Managing live apps in the sidecar

Where the **Apps** sidecar is enabled in the **Antigravity App** (in a **Remote** conversation) and on [antigravity.google.com](https://antigravity.google.com), open **Apps** in the right side panel to manage deployments without running commands. On **Antigravity Mobile**, **Antigravity CLI**, or any session without the **Apps** sidecar, manage deployments through chat.

![The Apps sidecar showing a No-cost Starter Tier project with three deployed Cloud Run apps, Cloud Run and mapped .cloud.run URLs, a 3 of 10 no-cost apps quota bar, and an Upgrade button](/assets/image/docs/apps/apps-sidecar-live.png)

The **Apps** sidecar includes the following controls:

*   **Project switcher**: Switch between active Google Cloud projects (Starter Tier projects show a **No-cost** label).
*   **Service list**: Check live status, edit the display **Name** or `.cloud.run` **URL**, copy or open the HTTPS URL, and click a service’s gear icon for Cloud Run details and metrics.
*   **Quota and Console**: Track your **10 no-cost apps** quota, click **Upgrade** on Starter Tier (or **Link Billing** on an unbilled standard project) to finish in the Google Cloud console without redeploying, or click **Console** in the footer to open the Google Cloud console.

To update a live app, ask Antigravity in chat to make your changes and redeploy to the same service. To take an app down, ask Antigravity in chat to delete the service and any mapped `.cloud.run` domain, or delete them in the Google Cloud console (deleting a service in the console doesn’t automatically remove its `.cloud.run` mapping).

### Custom `.cloud.run` domains

Every app gets an HTTPS Cloud Run URL. To map a custom `<subdomain>.cloud.run` domain at no additional cost, ask Antigravity in chat—or, where available, click the edit (pencil) icon on a service in the **Apps** sidecar, enter your subdomain, and click **Save**. You can also rename the app’s display **Name** in the same editor without changing its Cloud Run service ID; URL updates take about 8–10 seconds. If you map it in the sidecar and your app uses Google Sign-In, ask Antigravity in chat to authorize the new domain afterward.

![The Apps sidecar inline editor for renaming an app display name and mapping a custom .cloud.run subdomain](/assets/image/docs/apps/apps-domain-editor.png)

Custom `.cloud.run` subdomains must follow these rules:

*   **Uniqueness**: Must be globally unique across Google Cloud.
*   **Length and characters**: 6–63 lowercase letters (`a`–`z`), numbers (`0`–`9`), or hyphens (`-`); must start and end with a letter or number (no dots or paths, and can’t start with `xn--`).
*   **Disallowed segments**: Hyphen-separated Google Cloud region names (for example, `us-central1`) and `admin`, `api`, `auth`, `cloud`, `gcp`, `google`, `www`.
*   **Disallowed full subdomains**: `canary`, `development`, `preview`, `production`, `sandbox`, `staging`, `testing` (compound names such as `my-sandbox.cloud.run` are allowed). Other restricted names may also be rejected.

### Backends and Google Cloud APIs

*   **Firebase Auth (Google Sign-In)**: Antigravity creates or reuses a Firebase Web App, enables Google Sign-In, and authorizes your Cloud Run and `.cloud.run` redirect URIs when deployed or mapped in chat (allow up to a minute to propagate). If you map or change a `.cloud.run` domain in the **Apps** sidecar, ask Antigravity in chat to authorize the new domain.
*   **Cloud Firestore**: Antigravity provisions a Firestore database and deploys scoped `firestore.rules` (authenticated, user-scoped access by default, or public reads when requested).
*   **Firebase SQL Connect**: For relational databases, Antigravity provisions PostgreSQL backed by Cloud SQL for PostgreSQL (developer edition). Direct Cloud SQL databases exported from Google AI Studio aren’t compatible with this integration.
*   **Connected services**: Starter Tier projects can also connect to **Google Maps Platform** (using auto-provisioned Maps Demo Keys) and select end-user **Google Workspace APIs** (Drive, Docs, Sheets, Slides, Calendar, Gmail, Forms, Tasks, and Picker). Connected services aren’t Starter Tier services and are governed only by their own Terms of Service (Google Workspace APIs also follow a separate usage tiering model); see [Starter Tier connected services](https://docs.cloud.google.com/docs/starter-tier#connected-services).

**Bringing your own code?** Apps must listen on `0.0.0.0:${PORT:-8080}` in Cloud Run (Antigravity configures this automatically for apps it builds). Starter Tier direct uploads support Node.js (`nodejs24` / `nodejs22`), Python (`python314` / `python313`), and Go (`go126`, or `osonly24` for precompiled binaries).

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| **Can’t find Apps or connect Google Cloud** | Confirm you’re in a [Remote Agents](/docs/remote-agents) conversation (not a local session) and signed in with a personal **Google AI Pro** or **Google AI Ultra** account. Connect with that same personal Google Account from the in-chat prompt, the **Apps** sidecar (where available), or `/plugin` in **Antigravity CLI** rather than running `gcloud auth login`. If the **Apps** sidecar isn’t shown in your session, connect in chat or `/plugin` and manage deployments in chat. |
| **Account not eligible for Starter Tier** | Starter Tier eligibility requires no active or prior paid Cloud Billing account, sufficient account activity, and a supported territory (see [Google Cloud Starter Tier eligibility](https://docs.cloud.google.com/docs/starter-tier#eligibility)). Select or create a standard Google Cloud project with billing enabled instead. |
| **Terms of Service prompt during first deploy** | Review and confirm acceptance in chat so Antigravity can finish provisioning your no-cost Starter Tier project. |
| **Reached the 10-app Starter Tier limit** | Delete an unused Cloud Run service (and any attached `.cloud.run` mapping) in chat or in the Google Cloud console, switch to an existing billed project, or ask Antigravity in chat to upgrade your project (or click **Upgrade** in the **Apps** sidecar, where available) to link billing in place without redeploying. |
| **Existing repo fails to start on Starter Tier** | Starter Tier uploads your prebuilt workspace directly (`--no-build`). Make sure `.gcloudignore` does not exclude runtime dependencies such as `node_modules/` or built output folders. |
| **`.cloud.run` domain rejected** | Verify the subdomain is 6–63 lowercase letters, numbers, or hyphens, doesn’t start or end with `-`, isn’t already taken by another app, and follows the reserved-name rules in [Custom `.cloud.run` domains](#custom-cloudrun-domains). |
| **Google Sign-In fails after changing a `.cloud.run` domain** | Mapping or changing a `.cloud.run` domain in the **Apps** sidecar doesn’t update Firebase Auth automatically. Ask Antigravity in chat to authorize the new domain, then wait up to a minute for it to propagate. |

## Next steps

*   [Google Cloud Starter Tier overview](https://docs.cloud.google.com/docs/starter-tier): Supported services, eligibility criteria, and upgrade details.
*   [Remote Agents](/docs/remote-agents): Learn how cloud environments, GitHub resources, environment variables, and network secrets work.
*   [Antigravity Mobile](/docs/mobile/overview): Build, monitor, and deploy remote apps from Android, iOS, and iPadOS.