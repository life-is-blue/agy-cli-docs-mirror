# IDE extensions

Antigravity IDE extensions bring Google’s agentic development platform directly into your favorite editor. Without switching your development environment, you can converse with agents in dedicated side panels, review granular inline diffs, inspect interactive plans, and execute multi-step engineering tasks natively within your daily workflow.

* * *

## Supported IDEs and editors

### Visual Studio Code

Lightweight extension in the VS Code Marketplace for macOS, Linux, and Windows.

[Install & VS Code Guide](/docs/ide/extensions/vscode/)

![Antigravity in Visual Studio Code](/assets/image/blog/vscode-extension-marketplace.png?v=1c2434db)

### Visual Studio

Official VSIX extension for Visual Studio 2026 and .NET solution architectures.

[Install & Visual Studio Guide](/docs/ide/extensions/visual-studio/)

![Antigravity in Visual Studio 2026](/assets/image/blog/visual-studio-extension-marketplace.png?v=df21f46c)

### JetBrains

One-click installation for IntelliJ IDEA, PyCharm, WebStorm, GoLand, CLion, Rider, and more.

[Install & JetBrains Guide](/docs/ide/extensions/jetbrains/)

![Antigravity in JetBrains IDEs](/assets/image/blog/jetbrains-extension-marketplace.png?v=f6fde823)

### Android Studio

Agentic coding with Google Antigravity inside the Android Studio Agent tool window via the ACP Registry.

[Install & Android Studio Guide](/docs/ide/extensions/android-studio/)

![Antigravity in Android Studio](/assets/image/blog/android-studio-extension-marketplace.png?v=22f845fd)

### Zed

High-performance, native agentic editing in the Zed editor.

[Install & Zed Guide](/docs/ide/extensions/zed/)

![Antigravity in Zed](/assets/image/blog/zed-extension-marketplace.png?v=e61d6346)

### Xcode

Native agentic development inside Xcode for macOS, iOS, iPadOS, watchOS, and visionOS.

[Install & Xcode Guide](/docs/ide/extensions/xcode/)

![Antigravity in Xcode](/assets/image/blog/xcode-extension-marketplace.png?v=6b889a1b)

### Eclipse

Agentic workflows, multi-step task execution, and diff reviews inside Eclipse on macOS, Linux, and Windows.

[Install & Eclipse Guide](/docs/ide/extensions/eclipse/)

Antigravity integrates with editors in two ways:

*   **Built-in panel extensions** (**Visual Studio Code**, **Visual Studio**, and **Eclipse**): Run the Antigravity App agent interface directly inside your editor.
*   **Agent Client Protocol (ACP) integrations** (**JetBrains IDEs**, **Android Studio**, **Zed**, and **Xcode**): Connect through the [Agent Client Protocol (ACP)](https://agentclientprotocol.com) inside your editor’s native AI chat panel. JetBrains IDEs, Android Studio, and Zed run on Antigravity CLI’s ACP server (`agy acp`), sharing your CLI [permissions](/docs/permissions?tab=cli) and [hooks](/docs/hooks?tab=cli).

### Agent Client Protocol (ACP) and other editors

Antigravity also works in other editors that support the [Agent Client Protocol (ACP)](https://agentclientprotocol.com). Antigravity CLI includes an ACP server, `agy acp`, which JetBrains IDEs, Android Studio, Zed, and other ACP clients launch—either through the ACP Registry or by configuring `agy acp` directly—to run the agent in their own chat panel. Available features depend on the editor.

[Agent Client Protocol (ACP)](/docs/ide/extensions/acp)Connect JetBrains IDEs, Android Studio, Zed, and other ACP clients to Antigravity CLI.

* * *

## Authentication and licensing

Antigravity uses a unified authentication system across all IDE extensions, the Antigravity CLI, and the Antigravity App (desktop). Your sign-in determines your model entitlements, quota limits, and data privacy policies.

Note

**Upgrading from an earlier ACP extension release?** JetBrains IDEs, Android Studio, and Zed now run on the Antigravity CLI ACP server (`agy acp`). Previously stored credentials don’t carry over—sign in once when prompted after updating. Your existing conversations are imported automatically when you reopen them.

### Individual developers

If you are an individual developer, you can sign in with any personal Google Account:

1.  Open the Antigravity panel (or select **Antigravity** in your editor’s AI agent panel or settings) and click **Sign In**.
2.  Complete authentication in your default web browser.
3.  Your session automatically connects to your account to use your plan’s model credits and rate limits (including the free tier).

[Antigravity pricing and plans](/pricing)Explore available plans, credit limits, and developer pricing.

### Enterprise teams and organizations

For enterprise developers, Antigravity integrates directly with **Gemini Enterprise** and Google Cloud governance:

1.  In VS Code, Visual Studio, or Eclipse, open the Antigravity panel and select **Use Business Account**. In IntelliJ-based IDEs, Android Studio, and Zed, choose **Continue with Google** when prompted to open the browser sign-in page, then select **Use Business Account** (or choose **Gemini Enterprise Agent Platform** for ADC). In Xcode, select **Antigravity** under **Xcode** > **Settings** > **Intelligence** and click **…** to sign in.
2.  Under **Business Account Sign In**, choose your organization’s sign-in method:
    *   **Standard Google Cloud, Google Workspace, or Cloud Identity accounts**: Click **Continue with Google Cloud**.
    *   **BYOID / Workforce Identity Federation (WIF)**: Skip **Continue with Google Cloud**, expand **Use Advanced SSO Config**, paste your administrator’s provider resource name into **WIF Config**, and click **Sign In with SSO**.
3.  Complete browser authentication, then select your billing model and license (or target **Google Cloud Project** and **Region** when prompted).
4.  **Enterprise guarantees**: Review the following enterprise protections:
    *   **Data privacy**: Your code, prompts, and agent transcripts are **never** used to train Google foundation models.
    *   **Compliance**: All agent interactions operate under the enterprise-grade Google Cloud Terms of Service.
    *   **Security**: Respects your organization’s IAM policies, VPC Service Controls (VPC-SC), and custom dual-region or sovereign cloud boundaries.

[Gemini Enterprise documentation](/docs/enterprise)Learn more about enterprise deployment, IAM role mapping, VPC Service Controls, and data residency.