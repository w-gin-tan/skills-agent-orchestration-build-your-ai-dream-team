# Project Pulse dashboard implementation plan

## Summary

Build a polished, responsive Project Pulse dashboard for Mona using the repository's existing lightweight web-app approach. The dashboard should present projects in clear cards, make status and priority easy to scan, work across screen sizes, and remain usable with keyboard and assistive technology. Keep the implementation deterministic and avoid adding dependencies unless repository research during implementation shows they are necessary.

## Responsibilities and file assignments

| Agent | Assigned files | Responsibility |
| --- | --- | --- |
| **Designer** | `app/styles.css` | Define the responsive visual system and dashboard styling: clear hierarchy, readable spacing and typography, contrast, status and priority treatments, rounded cards, subtle shadows, and accessible focus states. Use stable hooks such as `.dashboard` and `.project-card` (and coordinate any additional selectors with the Coder). |
| **Coder** | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` | Build the semantic dashboard structure, load and render project records from the JSON data, handle loading or invalid-data errors clearly, and create a deterministic launch configuration that opens `index.html` from the `app` working directory. Keep markup hooks aligned with the Designer's CSS. |
| **Orchestrator** | Integration; no implementation file assignment | Confirm the data/markup/CSS contract before parallel implementation, keep file scopes separate, integrate the result, and verify the dashboard and launch experience. |

## Ordered implementation steps and dependencies

1. **Agree on the contract (Orchestrator, before implementation).** Confirm the project record fields and status/priority values with the Coder, and agree on the CSS hooks and semantic regions with the Designer. Keep the data in `app/project-data.json`; do not introduce a framework or build system without a demonstrated need.
2. **Implement in parallel after the contract is agreed.**
   - **Coder:** create `app/index.html` with semantic page structure and accessible project-card regions; load `app/project-data.json`; render project names, summaries, status, priority, and any agreed project metadata. Include clear loading and error states.
   - **Designer:** create `app/styles.css` using the agreed hooks. Ensure the dashboard and cards reflow at narrow widths, text and badges remain legible, and interactive elements have visible focus.
   - **Coder:** create `.vscode/launch.json` with the assigned app working directory and a predictable way to open `index.html`. If the page fetches the JSON file at runtime, use a local HTTP-serving approach rather than relying on browser access to local files.
3. **Integrate and verify (Orchestrator with Coder and Designer).** Review the rendered result against the agreed data and selector contracts, resolve any mismatches in the responsible file, and run the validation checks below.

## Dependencies and parallel work

- The **data shape and CSS selector contract** are prerequisites for parallel implementation. Agree them first to avoid mismatched HTML, JSON, and styles.
- Once that contract is fixed, the Designer's `app/styles.css` and the Coder's `app/index.html` / `app/project-data.json` can be implemented in parallel because their file assignments do not overlap.
- `.vscode/launch.json` can be prepared in parallel with those files, but its final behavior depends on whether the page needs an HTTP server to load `project-data.json`; verify that the launch experience supports the selected data-loading approach.
- Integration and browser validation must happen after the assigned files are implemented.

## Validation expectations

- Confirm `app/project-data.json` is valid JSON and includes representative records for the agreed fields and status/priority values.
- Open the dashboard using the launch configuration; verify the page and project data load without console errors or failed requests.
- Check that project cards, status badges, and priority treatments are visible and readable at desktop and narrow/mobile viewport widths.
- Check keyboard navigation and visible focus, semantic headings/regions, and text/background contrast.
- Exercise loading and malformed/unavailable data behavior so failures are communicated rather than silently presenting an empty or successful-looking dashboard.
- Confirm `.vscode/launch.json` is strict JSON, uses `${workspaceFolder}/app` as its working directory, and opens `index.html` reliably.
