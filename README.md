# Deep Indigo Glass for n8n

![Version](https://img.shields.io/badge/version-1.0.2-6366f1)
![License](https://img.shields.io/badge/license-MIT-818cf8)

An unofficial browser-side UserCSS theme for n8n, featuring deep indigo gradients, glass-inspired surfaces and subtle hover transitions.

## Features

- Redesigned workflow canvas, node editor, AI chat and logs
- Indigo styling for credentials, executions, data tables and settings
- Consistent dropdowns, dialogs and code editor surfaces
- Preserved service icons and functional status colors

## Installation

1. Install [Stylus](https://add0n.com/stylus.html) for your browser.
2. [**Install Deep Indigo Glass**](https://raw.githubusercontent.com/kertomaj/deep-indigo-glass-n8n/main/deep-indigo-glass.user.css) and confirm installation in Stylus.
3. Disable any other n8n themes and refresh n8n.

### Custom self-hosted domain

Open the theme in the Stylus editor. Add your own URL to each of the three general `@-moz-document` sections and the two Settings-only sections, using the appropriate URL prefix:

| Section | Additional URL prefix |
| --- | --- |
| General | `url-prefix("https://your-n8n-domain.com/")` |
| Settings only | `url-prefix("https://your-n8n-domain.com/settings")` |

Separate each added condition with a comma. In the Stylus section UI, the equivalent is **URL beginning with**. Keep the Settings-only sections restricted to `/settings` so their relational selectors are inactive during workflow execution. A global included-sites override can defeat that separation. Save and refresh n8n. If you customize the source, keep a backup and reapply your domain configuration when installing a new version manually.

Localhost on port 5678, 127.0.0.1 on port 5678 and n8n.cloud are included by default.

## Installation Demo

![Animated installation guide](screenshots/installation-demo.gif)

*Illustrated installation walkthrough (not a live screen recording).*

## Compatibility

Version 1.0.2 is based on the Performance Test build, tested by the author on a large workflow in self-hosted n8n using Firefox. The author confirmed that editor lag during execution disappeared in that test. Green success indicators and the native execution animation are retained. The publication cleanup was checked with a CSS parser. Performance can vary with workflow size and browser, and other browsers and n8n versions have not yet been verified. The theme changes browser presentation only; no server-side installation is required.

## Screenshots

### Overview

![Overview](screenshots/overview.webp)

### Workflow Editor

![Workflow Editor](screenshots/workflow-editor.webp)

### Node Editor

![Node Editor](screenshots/node-editor.webp)

### AI Chat and Logs

![AI Chat and Logs](screenshots/ai-chat.png)

### Executions

![Executions](screenshots/executions.webp)

### Settings

![Settings](screenshots/settings.webp)

## Feedback & Support

Your feedback helps improve Deep Indigo Glass. Choose the appropriate template:

- [Report a bug](https://github.com/kertomaj/deep-indigo-glass-n8n/issues/new?template=bug_report.md)
- [Suggest a feature](https://github.com/kertomaj/deep-indigo-glass-n8n/issues/new?template=feature_request.md)
- [Share a compatibility report](https://github.com/kertomaj/deep-indigo-glass-n8n/issues/new?template=compatibility_report.md)

Please check [existing issues](https://github.com/kertomaj/deep-indigo-glass-n8n/issues) before submitting. Remove credentials, tokens, private URLs and personal data from screenshots.

## Support the Project

If you enjoy Deep Indigo Glass, consider giving the repository a ⭐ star. It helps others discover the theme and supports its continued development.

## License

[MIT](LICENSE) — Copyright (c) 2026 kertomaj.

This independent community project is not affiliated with n8n.
