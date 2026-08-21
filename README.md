# shared-html

Generic HTML artifacts from Claude.ai, published via GitHub Pages so they can
be handed to other AI tools (or anyone) as a plain URL.

## ⚠️ Read before adding anything

GitHub Pages serves these files to **anyone with the link**. This repo is a
publishing surface, not a workspace.

**Never commit here:**
- Client names, client data, or engagement identifiers
- Tenant IDs, workspace GUIDs, endpoints, connection strings
- Anything from a private repo that has not been explicitly sanitized

Client-specific demos belong in `dma-demos` (private). If in doubt, it does
not go here.

## How to add an artifact

1. Save the Claude.ai HTML into `artifacts/<short-kebab-name>.html`
2. Sanitize it — strip client names, GUIDs, internal URLs
3. Add a row to the table in `index.html`
4. Commit and push; Pages redeploys automatically

## Live URL

Once Pages is enabled: `https://huron-dma-org.github.io/shared-html/`

Link an individual artifact as
`https://huron-dma-org.github.io/shared-html/artifacts/<name>.html`
