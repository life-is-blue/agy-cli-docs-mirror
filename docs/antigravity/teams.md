# Gemini Team plans

**Gemini Team** plans give organizations up to **200 seats**, predictable per-user Antigravity usage, and centralized administrator controls in the **[Gemini Admin Console](https://gemini.admin.google.com)**—with no Google Cloud project or existing Google Workspace subscription required.

## Plans and included usage

Available to eligible direct-online teams and businesses (with or without Google Workspace) in [supported regions](/docs/faq#business-and-workspace-regional-availability) for up to **200 seats** combined across Standard and Premium (see [Plans and pricing](/pricing?tab=business)):

Eligibility: resold accounts and net-terms billing

**Reseller-managed (resold) Google Workspace accounts** and **net-terms (invoiced) billing** are not yet available for Gemini Team plans. If your organization uses a resold account or net-terms billing, deploy **[Gemini Enterprise plans](/docs/enterprise)** (via the [Google Cloud console](https://console.cloud.google.com), [Google Cloud Sales](https://cloud.google.com/contact/gemini-enterprise), or your authorized reseller) or connect a [Google Cloud project via the Gemini API](/docs/gemini-api) instead.

Team Standard

Per-seat subscription with per-user quota (shared with Gemini agent) for teams getting started.

[Buy Team Standard →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)

Team Premium

Per-seat subscription with **5x more usage** per user for high-volume engineering teams.

[Buy Team Premium →](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)

| Feature | How it works |
| --- | --- |
| **5-hour and weekly quotas** | Each licensed seat includes independent **5-hour** and **weekly** Gemini quotas shared between Antigravity and Gemini agent. Both windows start on your first prompt and reset to 0% used (100% remaining in Antigravity) when they expire. |
| **Check live usage** | Open **Settings** > **Models** (or **View Usage** in the model selector) in the Antigravity App, or run [`/usage`](/docs/cli/commands/usage) in the Antigravity CLI. See [model availability](/docs/faq#how-do-i-access-third-party-models-with-a-work-account). |
| **Pay-as-you-go overages** | Add shared prepaid credits in the Gemini Admin Console—or stack Gemini Team plans with [Workspace pay-as-you-go](/docs/workspace#set-up-pay-as-you-go). When on, hitting a limit spills over automatically to prepaid credits; when off, requests pause until the displayed reset time. |

## Set up Gemini Team plans

1.  **Subscribe to Team Standard or Team Premium**
    
    Choose **[Buy Team Standard](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtstandard)** or **[Buy Team Premium](https://workspace.google.com/solutions/routing?uj=agy&uj=entrypoint-xpaxs-agymarketinggtpremium)** and sign in with your `@yourcompany.com` work email. No existing Google Workspace subscription or Google Cloud project is required.
    
2.  **Confirm Antigravity access is turned on**
    
    Turning Antigravity on or off is managed in the [Google Admin console](https://admin.google.com) under **Apps > Additional Google services > Google Cloud Platform > AI developer tools settings**. Confirm that access is allowed for **AI developer tools** (enabled by default unless an administrator has already turned it off).
    
3.  **Assign seats and configure policies**
    
    Open the **[Gemini Admin Console](https://gemini.admin.google.com)** to assign seats (up to 200 combined) and manage [Antigravity security, feature, and model policies](/docs/business/gemini-admin-console)—including allowed models, permission presets (**Request Review**, **Auto**, or **Turbo**), Remote Control, Hosted remote agents, browser access, and MCP servers.
    
4.  **Sign in to Antigravity**
    
    Team members install a supported client and sign in with **Continue with Google** using their `@yourcompany.com` account (see [sign-in steps](/docs/workspace#sign-in-with-a-workspace-account)).
    

## Models and supported surfaces

| Category | Details |
| --- | --- |
| **Included Gemini models** | Base plan quota covers **Gemini Neon**, **Gemini Carbon**, **Gemini Helium**, **Gemini Hydrogen**, and **[Orchestrator](/docs/models#orchestrator)** _(dynamically pairs administrator-enabled planner and executor models)_. |
| **Third-party models** | **Claude Sonnet 5.5 (thinking)** and **Claude Opus 5.5 (thinking)** are available via **pay-as-you-go** with prepaid credits when enabled in the Gemini Admin Console (see [third-party models FAQ](/docs/faq#how-can-i-access-third-party-models-with-a-work-account)). |
| **Enterprise-only models** | **Gemini Argon** and **Gemini 3.8 Flash** are available on [Gemini Enterprise](/docs/business/models) only. |
| **Supported clients** | **Antigravity App**, **Antigravity CLI (`agy`)**, and **[IDE extensions](/docs/ide/extensions)** (VS Code, Visual Studio, Eclipse, JetBrains IDEs, Android Studio, Zed, and Xcode). |
| **Built-in browser** | Includes the [built-in browser and browser agent](/docs/browser) in the Antigravity App, enabled by default unless turned off by your administrator in the [Gemini Admin Console](/docs/business/gemini-admin-console). |
| **Remote features** | **[Remote Control](/docs/remote-control)** and **[Remote Agents](/docs/remote-agents)** (`antigravity.google.com/remote` and [Antigravity Mobile](/docs/mobile/overview/#eligibility) on Android, iOS, and iPadOS) when enabled by your administrator _(off by default; see [remote feature requirements](/docs/business/gemini-admin-console#remote-features))_. |
| **Not supported** | Standalone **Antigravity IDE** is for personal Google Accounts only. |

## Terms and compliance scope

Team Standard and Team Premium usage is governed by the [Antigravity Terms of Service](/terms) and [Google’s privacy notices](/privacy). By default, your company data is not used to train AI models. **Regional data residency (DRZ)**, **Workforce Identity Federation (BYOID)**, **VPC Service Controls**, self-serve **Cloud Audit Logs** (and CMEK on Cloud Logging buckets), and [Google Cloud compliance offerings](https://cloud.google.com/security/compliance) such as **HIPAA** are not supported on Gemini Team plans.

Need Google Cloud governance, resold or invoiced billing, or more than 200 seats?

Organizations with reseller-managed (resold) accounts, net-terms (invoiced) billing, more than 200 seats, pooled quotas, or Google Cloud compliance controls should deploy **[Gemini Enterprise plans](/docs/enterprise)** on Google Cloud.

## Related guides

[Google Workspace accounts](/docs/workspace)Set up Workspace pay-as-you-go prepaid credits, check edition eligibility, and manage Gemini Admin Console settings.

[Gemini Enterprise plans](/docs/enterprise)Deploy Gemini Enterprise with unlimited seats, pooled quotas, and Google Cloud compliance controls.