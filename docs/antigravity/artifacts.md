# Artifacts

Available on: Antigravity App, Antigravity Mobile, Antigravity CLI, Web, IDE extensions (VS Code, Visual Studio, Eclipse), Antigravity IDE

An **artifact** is a structured deliverable created by the agent to accomplish its task and communicate its progress and thinking to you. Artifacts include rich Markdown plans (implementation plans), code diffs, architecture diagrams, images, and browser recordings.

As agents become more autonomous and execute complex tasks over longer periods, artifacts enable asynchronous collaboration. You don’t need to carefully monitor every individual tool call or step synchronously; instead, you review high-level deliverables at key milestones.

## Reviewing artifacts across surfaces

Artifacts are primarily generated when you plan work with [`/plan`](/docs/plan), and are accessible across the Antigravity App, Antigravity Mobile, and Antigravity CLI.

### Antigravity App

The desktop app features a visual sidebar and review pane specifically optimized for displaying, organizing, and managing rich artifacts:

*   **Plans, diffs, and media**: Inspect interactive plans, review visual code diffs, read PDFs in the built-in viewer, and play back audio, video, and browser recordings (up to 200 MB per streamed file) directly in the side panel.
*   **Export as PDF**: On rendered Markdown artifacts, open the overflow menu in the artifact header and choose **Export as PDF** to save or print a formatted copy.
*   **Interactive HTML**: Open interactive widgets that the agent builds, for example with [`/generative_ui`](/docs/commands/generative-ui), and use them in the side panel. Press Cmd + F (macOS) or Ctrl + F (Windows and Linux) to search inside the view, or select text to choose **Comment** or **Add to Chat**.
*   **Refresh from disk**: Click **Refresh** in the artifact header to reload the latest contents after external edits.

### Antigravity Mobile

Antigravity Mobile renders deliverables natively on Android, iOS, and iPadOS so you can verify progress on the go:

*   **Rich viewers**: Inspect Markdown plans, syntax-highlighted code blocks, LaTeX math, carousels, interactive HTML embeds, inline PDFs (Jetpack PDF on Android; PDFKit on iOS), inline video playback, zoomable images, and **Review Changes** unified diffs—then export via native **Save** or **Share**.
*   **Foldable, tablet, iPhone Duo, and iPad split view**: Open artifacts and code diffs in a persistent right-hand inspector alongside your conversation on unfolded Android foldables, Android tablets, unfolded iPhone Duo, and iPad.
*   **Inline artifact comments and Quote**: Select passages in Markdown artifacts to add inline **Comments** (queued into a review or sent immediately), or select text in an agent response and tap **Quote** to stage the passage above the composer. (For inline diff line comments, open the synced conversation in the desktop Antigravity App.)

### Antigravity CLI

In the terminal interface, the TUI partitions artifact review into two interactive layers: the **Artifact Picker** overlay (a checklist menu with approval statuses, inline previews, and a collapsible media drawer) and the **Artifact Detail Viewer** (a full-screen viewer with line commenting, heading outlines, and Mermaid diagram rendering).

#### Open the artifact picker (`/artifact`)

When the agent generates or modifies deliverables that require approval, a notification appears in your terminal status bar (`/artifact to review`). Run `/artifact` (or press Ctrl + R in the prompt box) to open the full-screen **Artifact Picker**:

```text
                                                                                                    10 artifacts · /artifact to review
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
>
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
Action required (10 left)
› [ ] new release_notes.md   open  approve reject
  utils.py
  [ ] new performance_report.md
  api_client.py
  config_manager.py
  [ ] new user_guide.md
  run_tests.py
  data_processor.py
  [ ] new system_architecture.md
  [ ] new project_overview.md

Keyboard: ↑/↓ Navigate  y/n Approve/reject  shift+a Approve all  p Preview  esc Done
```

##### Picker keybindings

| Key | TUI command | Action |
| --- | --- | --- |
| ↑ / ↓ | `navigation.up` / `navigation.down` | Move the selection up or down through the artifact list. |
| h / l | `navigation.left` / `navigation.right` | Toggle focus between inline row actions (**open**, **approve**, and **reject**; ← / → also work). |
| p | `—` | Toggle a 12-line inline file preview directly under the selected row. |
| y / n | `confirm.yes` / `confirm.no` | Approve (`✓ approved`) or reject (`✗ rejected`) the highlighted file. |
| Shift + A / Shift + R | `—` | Bulk-approve or bulk-reject all pending actionable files. |
| Enter | `cli.enter` | Run the focused action (opens the detail viewer when `open` is focused). |
| Esc | `cli.escape` | Save review decisions, submit approvals or rejections to the agent, and return to the prompt box. |

Visual assets (PNG, JPG, WebP, SVG, MP4, and WebM) appear under a collapsible **Media** drawer. Highlight **Media** and press Enter to expand it, then highlight an item and press Enter to open it in your operating system’s native viewer.

#### Inspect, comment, and render diagrams in the detail viewer

Select `open` (or press Enter on a highlighted file) to launch the **Artifact Detail Viewer**:

*   **Navigate**: Scroll with `j`/`k` (or arrow keys), press `g` to jump to the top, Shift + G to jump to the bottom, `l` to toggle line numbers, and t to open the Markdown heading outline overlay.
*   **Add line comments**: Position your cursor on a line, press `c` to open the inline comment editor, type your feedback, and press Esc to attach it (marked with `💬`). Press `d` on a commented line to delete the comment.
*   **Render rich Markdown and Mermaid diagrams**: The viewer renders alert callouts, flattens carousels into labeled slides, and lets you press `m` to cycle Mermaid diagrams between **Kitty graphics image** (in Kitty-compatible terminals such as Kitty and Ghostty; zoom with Ctrl + \= and Ctrl + \-), **ASCII box art** (default), and **Raw code**.

Press Esc to close the detail viewer and return to the picker.

## Interactive steering and feedback

Feedback is a core mechanism of the artifact workflow. Depending on your configuration, the agent pauses at intermediate milestones and requests review on its plans or code edits before executing them:

*   **Steering the agent**: If an artifact (such as an implementation plan) doesn’t align with your goal, you can provide inline text feedback to steer the agent’s thinking in the proper direction before it modifies any local files.
*   **Granular control**: This approval loop ensures that you remain in the driver’s seat, allowing the agent to operate with high autonomy while maintaining strict human-in-the-loop validation.

## Next steps

*   **[Implementation plan](/docs/implementation-plan)**: Review, comment on, and approve plan artifacts, and configure your plan review policy.
*   **[Walkthrough](/docs/walkthrough)**: Inspect end-of-task verification summaries, test results, and embedded visuals.
*   **[Visual screenshots](/docs/screenshots)**: Capture and annotate browser screenshots as image artifacts.
*   **[Review changes](/docs/review-changes)**: Inspect file diffs, leave line comments, and commit changes across App, Mobile, and CLI.
*   **[Managing conversations](/docs/cli/conversations)**: Resume, fork, and rewind Antigravity CLI sessions.