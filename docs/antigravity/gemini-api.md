# Pay as you go (Gemini API)

Pay only for the tokens you consume—with **$0 seat fees** and no subscription required—matching the **[API key tab on Plans and pricing](/pricing?tab=api)**. Choose the path that fits your workflow:

Gemini API (Google AI Studio)

Bring a personal Gemini API key billed per token through Google AI Studio—no Google Cloud project required.

*   **Best for**: Individual developers, fast prototyping, local CLI sessions, and Python SDK scripts.
*   **Surfaces**: Antigravity App _(local chats, personal accounts)_, CLI, and [Python SDK](/docs/sdk/overview).

[Set up a Gemini API key →](#gemini-api-google-ai-studio)

Gemini Platform API (Google Cloud)

Connect a Google Cloud project or Cloud API key billed to Cloud Billing under the [Google Cloud Terms of Service](https://cloud.google.com/terms).

*   **Best for**: Teams, CI/CD, regional endpoints (`global`, `us`, `eu`), telemetry off, and Model Garden partner models (Claude).
*   **Surfaces**: Antigravity App, CLI, [IDE extensions](/docs/ide/extensions), [Python SDK](/docs/sdk/overview), and headless ADC.

[Connect a Google Cloud project →](#gemini-platform-api-google-cloud)

## Compare the two paths

| Detail | Gemini API (Google AI Studio) | Gemini Platform API (Google Cloud) |
| --- | --- | --- |
| **Best for** | Individuals, quick prototyping, local CLI and SDK scripts | Teams, production CI/CD, regional endpoints, and partner models |
| **Supported surfaces** | Antigravity App _(local chats on personal accounts)_, CLI, Python SDK | Antigravity App, CLI, [IDE extensions](/docs/ide/extensions), Python SDK, headless ADC |
| **Available models** | Gemini models only _(no Claude partner models or Orchestrator)_ | Gemini models _(including Gemini Argon)_, [Orchestrator](/docs/models#orchestrator), and Model Garden partner models _(Claude)_ |
| **Setup and billing** | API key in [Google AI Studio](https://aistudio.google.com/apikey) _(no Google Cloud project)_ | Google Cloud project + Cloud Billing (`aiplatform.googleapis.com`), or a Google Cloud API key |
| **Terms and data use** | [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms) _(data handling differs between free and paid AI Studio billing tiers)_ | [Google Cloud Terms of Service](https://cloud.google.com/terms) _(telemetry off; prompts and code aren’t used to train models)_ |

Need team seat quotas or centralized organization controls?

Compare all work-account paths on **[Business overview](/docs/business)**: **[Gemini Team plans](/docs/teams)** (Standard or Premium, up to 200 seats, zero Google Cloud setup), **[Google Workspace pay-as-you-go](/docs/workspace#set-up-pay-as-you-go)** (shared prepaid credits in the Gemini Admin Console in [supported regions](/docs/faq#business-and-workspace-regional-availability), zero Google Cloud setup), or **[Gemini Enterprise plans](/docs/enterprise)** (pooled quotas and Google Cloud compliance).

* * *

## Path 1: Gemini API (Google AI Studio)

Use a personal Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) to bill token usage directly to your Gemini API account with no Google Cloud project setup. Usage is governed by the [Gemini API Additional Terms of Service](https://ai.google.dev/gemini-api/terms) and supports **Gemini models only** (no third-party partner models or Orchestrator).

### Antigravity App

Available for **personal Google Accounts** in the desktop **Antigravity App** _(not supported on Google Workspace, Gemini Enterprise, Web, Mobile, IDE extensions, or over Remote Control)_.

1.  **Create an API key**: Generate a Gemini API key in [Google AI Studio](https://aistudio.google.com/apikey).
2.  **Sign in to the desktop App**: Sign in with your personal Google Account.
3.  **Add your key in Settings**: Open **Settings** > **Models** > **API Keys**, paste your key into **Gemini API Key**, and press Enter (or click outside the field) to save it to your OS credential store.
4.  **Relaunch Antigravity App**: Click **Relaunch** next to **Inactive — Relaunch to apply**. After relaunch, the status changes to **Active**.

Your API key bills **local conversations and commit message generation** (Gemini models only) and doesn’t fall back automatically to your Antigravity plan quota on rate-limit or auth errors. Cloud (remote) conversations and voice features continue using your Antigravity plan. To switch back to plan quota, delete the saved key and relaunch. For key storage and full limitations, refer to **[Bring your own Gemini API key](/docs/models#bring-your-own-gemini-api-key)**.

### Antigravity CLI

Run **Antigravity CLI (`agy`)** directly against the Gemini API without signing in to a Google Account—ideal for headless runs and CI pipelines.

1.  **Create an API key**: Generate a key in [Google AI Studio](https://aistudio.google.com/apikey).
    
2.  **Opt in to the Gemini backend**: Add `"modelProvider": "gemini"` to `~/.gemini/antigravity-cli/settings.json` _(exporting `GEMINI_API_KEY` alone without `modelProvider` leaves default account sign-in active)_:
    
    ```json
    {
      "modelProvider": "gemini"
    }
    ```
    
3.  **Export your key and launch `agy`**: The CLI reads `GEMINI_API_KEY` (not `GOOGLE_API_KEY`):
    
    ```bash
    export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
    agy
    ```
    
    _(Optional)_ To route requests through a custom Gemini-compatible endpoint or proxy, also export `GOOGLE_GEMINI_BASE_URL="https://your-endpoint.example.com"`.
    

To revert to account sign-in or troubleshoot CLI API keys, see [Using a Gemini API key](/docs/install?tab=cli#using-a-gemini-api-key).

### Antigravity SDK

Export `GEMINI_API_KEY` and initialize `LocalAgentConfig()` (or pass `api_key` directly) in the **[Antigravity Python SDK](/docs/sdk/overview)**:

```bash
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig()  # Reads GEMINI_API_KEY, or pass api_key="YOUR_GEMINI_API_KEY"

async with Agent(config) as agent:
    response = await agent.chat("Summarize the architecture of this repo.")
    print(await response.text())
```

For model targets and custom endpoints, see [Models and configuration](/docs/sdk/models).

* * *

## Path 2: Gemini Platform API (Google Cloud)

Connect a Google Cloud project to route requests through the **Gemini Platform API** (`aiplatform.googleapis.com`) under the [Google Cloud Terms of Service](https://cloud.google.com/terms). Telemetry is off, your prompts and code aren’t used to train models, **Orchestrator** is supported, and partner models (Anthropic Claude) appear automatically once enabled in Model Garden.

### One-time Google Cloud project setup

A project owner or administrator completes these steps once in the [Google Cloud console](https://console.cloud.google.com):

1.  **Select or create a project**: Choose an existing project or [create a new one](https://console.cloud.google.com/projectselector2).
2.  **Verify Cloud Billing**: Link the project to an active [Cloud Billing account](https://console.cloud.google.com/billing) and optionally configure [budget spend alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps).
3.  **Enable the API**: Enable the [Gemini Platform API (`aiplatform.googleapis.com`)](https://console.cloud.google.com/apis/library/aiplatform.googleapis.com) _(listed as **Agent Platform API** in the Google Cloud console)_ on the project.
4.  **Grant IAM access**: Grant each developer the **Agent Platform User** (`roles/aiplatform.user`) role on the project (or a custom role containing `aiplatform.endpoints.predict`).
5.  **Enable partner models (optional)**: To use Anthropic Claude models, [enable them in Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models) for your project.

### Connect your client

### Antigravity App

Works in the **Antigravity App** and **[IDE extensions](/docs/ide/extensions)** (VS Code, Visual Studio, Eclipse, JetBrains IDEs, Android Studio, Zed, and Xcode):

1.  **Sign in with Google**
    
    Click **Continue with Google** and authenticate in your browser.
    
    *   Already signed in? Open **Settings > Account** and click **Manage** next to **Your plan**.
2.  **Choose Google Cloud project billing**
    
    On **Select plan**, click **Use a Google Cloud project ID** and select **Gemini platform API**.
    
3.  **Enter your project ID and multi-region**
    
    *   **Provide Google Cloud Project**: Select or enter your **Project ID** (not the project display name).
    *   **Choose Region**: Pick **Global**, **United States**, or **Europe** (single-zone regions such as `us-central1` aren’t used here).
    *   Click **Next**.
    
    ![The Use a Google Cloud project ID screen in the Antigravity App with Gemini platform API selected, showing Provide Google Cloud Project set to acme-cloud-prod and Choose Region options for Global, United States, and Europe](/assets/image/docs/enterprise/select-billing-model-paygo.png)
    

To switch projects or regions later, open **Settings > Account > Manage**.

### Antigravity CLI

**Interactive sign-in:**

1.  **Start a fresh sign-in**: Run `agy` (run `/logout` first if you’re already signed in).
2.  **Choose Pay As You Go**: Select **Continue with Google**, complete browser sign-in, then select **Other billing options** → **Pay As You Go**.
3.  **Enter your project and region**: Enter your **Google Cloud Project ID** and choose `global`, `us`, or `eu`.

To switch projects or regions later, run `/logout` and sign in again.

**Headless servers and CI (Application Default Credentials):**

For automated environments without browser OAuth, authenticate with [Application Default Credentials](/docs/business/authentication#application-default-credentials-adc):

```bash
gcloud auth application-default login --project YOUR_PROJECT_ID
export AGY_ADC_AUTH=true
export GOOGLE_CLOUD_LOCATION="global" # or "us" / "eu"
agy
```

### Antigravity SDK

In the **[Antigravity Python SDK](/docs/sdk/overview)**, choose **Standard Mode** (Google Cloud project + ADC, recommended for teams) or a **Google Cloud API key** for the **Gemini Platform API** (a standard project-bound key or a personal **Express Mode** key, no `gcloud` login):

**Standard Mode (Google Cloud project + ADC):**

Authenticate with [Application Default Credentials](/docs/business/authentication#application-default-credentials-adc), then pass `vertex=True` with your project and location:

```bash
gcloud auth application-default login --project YOUR_PROJECT_ID
```

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    vertex=True,
    project="your-google-cloud-project",
    location="global",  # or "us" / "eu" (or a regional endpoint)
)
```

**Google Cloud API key (project-bound or Gemini Platform API Express Mode):**

1.  **Create a Google Cloud API key**: Follow [Get a Google Cloud API key](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=expressmode):
    
    *   **Google Workspace or existing Google Cloud accounts**: Select **I’m an existing Google Cloud user with a billing account** to create a standard Google Cloud API key bound to your project.
    *   **Personal `@gmail.com` accounts (Express Mode)**: Create a projectless **Express Mode** API key for rapid onboarding without setting up a Google Cloud project.
2.  **Pass `vertex=True` with `api_key`**:
    
    ```python
    from google.antigravity import Agent, LocalAgentConfig
    
    config = LocalAgentConfig(
        vertex=True,
        api_key="YOUR_GOOGLE_CLOUD_API_KEY",
    )
    
    async with Agent(config) as agent:
        response = await agent.chat("Summarize the architecture of this repo.")
        print(await response.text())
    ```
    

Standard Mode vs. API keys and Express Mode

Don’t pass both `api_key` and `project`/`location` together in `LocalAgentConfig`—they are mutually exclusive. Express Mode targets projectless endpoints and doesn’t generate customer-accessible Data Access (`DATA_READ`) audit logs in Cloud Logging. For regional data residency, VPC Service Controls, or Cloud Audit Logs, use Standard Mode (`project` + `location` with ADC).

* * *

## Troubleshooting

*   **Permission `aiplatform.endpoints.predict` denied**: Ask a project administrator to grant your account the **Agent Platform User** (`roles/aiplatform.user`) IAM role on the project, and confirm Cloud Billing and `aiplatform.googleapis.com` are enabled.
*   **Selected model is not supported in the selected location**: Some preview models and image generation are available only in `global`. Sign out and sign back in with `global`, or choose another model (see [Regional endpoints](/docs/business/networking#regional-endpoints)).
*   **Anthropic Claude models don’t appear**: On a Google Cloud project, Antigravity displays only partner models enabled in [Model Garden](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/use-partner-models). Google AI Studio API keys support Gemini models only.
*   **`GEMINI_API_KEY` isn’t taking effect**: In the CLI, verify `"modelProvider": "gemini"` is set in `~/.gemini/antigravity-cli/settings.json`. In the desktop App, click **Relaunch** in **Settings** > **Models** > **API Keys** after saving or changing a key.

## Related pages

[Plans and AI credits](/docs/plans)Compare personal Free, Google AI Pro, and Ultra plans, baseline quotas, and AI credit overages.

[Business overview](/docs/business)Compare Gemini Team plans, Workspace pay-as-you-go, Gemini Enterprise, and Gemini API options.

[Google Workspace accounts](/docs/workspace)Enable Workspace pay-as-you-go with shared prepaid credits in the Gemini Admin Console—no Google Cloud project required.

[Gemini Enterprise plans](/docs/enterprise)Add pooled team quotas, centralized administrator controls, and Google Cloud compliance governance.