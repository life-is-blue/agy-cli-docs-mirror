# Gemini admin console

The **[Gemini Admin Console (`gemini.admin.google.com`)](https://gemini.admin.google.com)** is the shared administration surface for management of Antigravity across Gemini Team plans, Google Workspace pay-as-you-go, and certain Gemini Enterprise plans not managed in the Google Cloud console. Note it can also be used to manage day-to-day administration of Gemini for business. For Workspace account-level tasks (adding users, groups, Workspace admin roles, and enabling Google Cloud Platform or Additional Google services), continue using the [Google Admin console (`admin.google.com`)](https://admin.google.com) (see the [Gemini Team administrator guide](https://docs.cloud.google.com/gemini-enterprise/client/team/admin) and [About the Gemini Admin Console](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/about-the-gemini-admin-console)).

Open **Developer tools > Antigravity** (or **Antigravity** directly in the left navigation for Antigravity-only organizations) at [`gemini.admin.google.com/antigravity`](https://gemini.admin.google.com/antigravity).

Using Google Cloud–managed Gemini Enterprise?

If your organization needs Workforce Identity Federation (BYOID), regional data residency (`us` or `eu`), VPC Service Controls, self-serve Cloud Audit Logs (with CMEK for Cloud Logging buckets), or [Google Cloud compliance offerings](https://cloud.google.com/security/compliance) such as HIPAA, manage policies in the Google Cloud console instead—see [Admin controls and security](/docs/business/security) and [Gemini Enterprise plans](/docs/enterprise).

## Service access

*   **Gemini Team plans and Workspace pay-as-you-go**: Service access is managed in the [Google Admin console](https://admin.google.com) (not the Gemini Admin Console) under **Apps > Additional Google services > Google Cloud Platform > AI developer tools settings**. Allow access for **AI developer tools** to enable Antigravity for your organization (enabled by default unless an administrator has already turned it off). Individual users accept the [Antigravity Terms of Service](/terms) in-app on first sign-in.
*   **Gemini Enterprise (Gemini Admin Console)**: Antigravity is always enabled for Gemini Enterprise plans managed in the Gemini Admin Console.
*   **Policies**: Security, feature, and model policies for all three plans remain in the Gemini Admin Console below.
*   **Workspace super admins**: Don’t disable the **Gemini Enterprise** service in the [Google Admin console](https://admin.google.com) solely to turn off Antigravity.

## Security and local client policies

### Permission presets

Set the most permissive **Permission preset** developers can select:

| Preset | Sandbox | Behavior |
| --- | --- | --- |
| **Request Review** | On | Unsandboxed commands and outside-workspace file access require approval. |
| **Auto** _(default)_ | On | Background safety checks for unsandboxed commands; outside-workspace file access requires approval. |
| **Turbo** | Off | Terminal commands, outside-workspace file access, and allowed MCP and browser actions run automatically. |

Developers in the Antigravity App (`v2.37.0+`) can choose the selected preset or a stricter one (wildcard allow rules are stripped below **Turbo**). In Antigravity CLI, `auto` mode isn’t available on organization-managed accounts yet, so **Request Review** and **Auto** enforce sandboxed execution with prompts outside the sandbox and workspace.

### Browser and MCP

*   **Browser access**: Turn **Browser** on or off, set **Browser JavaScript** (**Disabled**, **Request review**, or **Allow** \[default\]), and restrict navigation with **Allowed URLs**.
*   **MCP servers**: Turn **MCP servers** on or off, with an optional **Allowed server configuration** JSON allowlist.

## Remote features

Available on eligible **[Gemini Team plans](/docs/teams)** (excluding standalone free trials without another active paid Google Workspace subscription) and **[Google Workspace pay-as-you-go](/docs/workspace#pay-as-you-go-eligibility)** (with pay-as-you-go turned on) when enabled by an administrator. Local clients require Antigravity App `2.40.0` or later or Antigravity CLI `1.5.28` or later (no minimum version on the web). These features and Antigravity Web aren’t supported for **Gemini Enterprise** accounts.

*   **[Remote Control](/docs/remote-control)** _(off by default)_: Allow or block browser-based control of local Antigravity sessions (`antigravity.google.com`). When off, reverse tunnels and remote handoff options are disabled.
*   **[Hosted remote agents](/docs/remote-agents)** _(off by default)_: Allow or block cloud-hosted remote agent conversations (`antigravity.google.com/remote`). Requires **Google Cloud Platform** and **Additional Google services** (without individual control) to be turned on in the Google Admin console.
*   **Remote agent permission preset**: Independently cap the most permissive preset allowed for cloud-hosted remote agents (**Request Review**, **Auto**, or **Turbo**).

## Model availability

Under **Allowed models**, choose which models developers can access:

| Setting | Included models |
| --- | --- |
| **All Gemini models** _(default)_ | First-party Gemini models (**Gemini Carbon**, **Gemini Neon**, **Gemini Helium**, and **Gemini Hydrogen**). _(**Gemini Argon** is available in the Google Cloud console and Gemini Platform API only.)_ |
| **All models, including third-party models** | First-party Gemini models plus **Claude Sonnet 5.5 (thinking)** and **Claude Opus 5.5 (thinking)** on **Gemini Team plans** and **Google Workspace pay-as-you-go** (off by default; pay-as-you-go with prepaid credits under the [Antigravity Terms of Service](/terms), no separate Anthropic clickthrough required). Third-party models aren’t available during free trials or on Gemini Enterprise plans managed in the Gemini Admin Console—use the [Google Cloud console](/docs/enterprise) path for Enterprise third-party models. |
| **Only selected models** | Allow specific models and thinking levels; disallowed models are removed from the model picker. |

**[Orchestrator](/docs/models#orchestrator)** appears automatically in the App and CLI whenever both **Gemini Carbon (`High`)** and **Gemini Hydrogen (`High`)** are allowed.

Third-party model billing

On **Gemini Team** plans, base plan quota covers Google Gemini models only—third-party partner models such as Claude require **Pay-as-you-go** with prepaid credits enabled in the Gemini Admin Console. Pay-as-you-go and third-party models are not available during free trial periods. See [How do I access third-party models with a work account?](/docs/faq#how-can-i-access-third-party-models-with-a-work-account).

## Usage, spend, and prepaid credits

Track your organization’s credit balance and spending under **Usage & spend** and **Billing** in the [Gemini Admin Console](https://gemini.admin.google.com):

![The Usage & spend page in the Gemini Admin Console for Acme Corp, showing Pay-as-you-go usage toggled on with a $100.00 prepaid credit balance, auto reload enabled, and a Buy credits action](/assets/image/docs/enterprise/workspace-gac-paygo.png)

*   **Balance & purchases**: View remaining credits and organization-level spend totals (per-user and per-product breakdowns aren’t available), and click **Buy credits** to top up.
*   **Credit terms**: Prepaid credits expire **1 year** after purchase, are non-refundable (except as allowed by the [Supplemental Paid Credit Terms](https://cloud.google.com/terms/supplemental-paid-credit)), and bill separately from Google Workspace (see [Manage prepaid credits](https://docs.cloud.google.com/gemini/enterprise/docs/manage-prepaid-credits)). Because usage deducts asynchronously, a brief negative balance can occur and must be cleared before usage resumes.
*   **Monthly spend limit**: Set a monthly maximum on auto-reload to cap replenishment. Per-project and per-user spend caps aren’t available on Workspace prepaid credits.
*   **Organization usage limits**: Limits for newly onboarded organizations start conservatively and increase automatically as billing history grows.

## Related guides

[Gemini Team plans](/docs/teams)Set up Gemini Team Standard or Team Premium (up to 200 seats) with per-user usage shared with Gemini agent.

[Google Workspace accounts](/docs/workspace)Enable Workspace pay-as-you-go prepaid credits, check edition eligibility, and onboard developers.

[Gemini Enterprise plans](/docs/enterprise)Compare Gemini Admin Console vs. Google Cloud console deployments for Gemini Enterprise.

[Google Cloud console](/docs/business/security)Configure Google Cloud console AI developer tools policies, VPC Service Controls, and Cloud Audit Logs.