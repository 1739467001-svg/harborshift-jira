# HarborShift | Berth Impact for Jira

A crane goes offline at berth B. Which vessel needs a new start time?

HarborShift is a read-only Forge issue panel for Jira Cloud. A dispatcher can inspect a suggested incident, apply it to a synthetic fleet, and follow a vessel from a delay table to the quay in 3D. The panel never edits a Jira issue.

![HarborShift simulation of a synthetic terminal](terminal.png)

## Try the incident

After a site administrator installs the app using the supplied Forge link, open a test issue in a browser that supports WebGL 2. Use the summary **Berth B crane offline**, the description **Volume: 110%** and no labels. Find **HarborShift | Berth impact** in the issue's app panels. Select **Read this issue**, verify the suggestion and click **Apply scenario**.

Keep **AI planner** on and **Prioritize longest wait** off. Open **Outage impact**. With the same arrivals, workload and weather, the twelve simulated vessels wait a combined 2,560 ship-minutes under normal conditions and 3,072 after the outage. Follow **Aurora** to see its start shift from 11:45 to 14:02. Changing to **Arrival order** answers a separate question about dispatch policy.

Try a second test issue titled **Berth B crane outage resolved**. The panel should flag the possible resolution for review and disable **Apply scenario**.

## Scope and support

The simulator uses synthetic traffic and a local service-time model. It recognizes a small set of English incident descriptions. Use only synthetic test issues. No additional service or model key is needed.

[Privacy](PRIVACY.md) · [Evaluation terms](TERMS.md) · [Support](https://github.com/1739467001-svg/harborshift-jira/issues)

Include browser version, steps to reproduce using synthetic data and the expected result. GitHub issues are public. Do not post actual Jira content, site addresses, account details or credentials.

Created by Junye Chen for Codegeist 2026 with development assistance from OpenAI Codex. The model and 3D renderer are shared with other HarborShift prototypes. This repository contains public evaluation documentation.
