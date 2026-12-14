# Xlake for Claude

A Claude plugin that connects the Xlake MCP server (`https://api.xlake.site/mcp`) and adds two skills:

- `find-opportunities`: search scholarships, fellowships, research programmes, grants, internships, hackathons and student jobs, then show each with its official link, deadline proof, status and the date Xlake last checked it.
- `deadlines`: what closes soon and what is expected to open soon, soonest first.

The server is read-only and needs no key or sign-in. Xlake does not store your questions.

## Install in Claude Code

In a Claude Code session:

    /plugin marketplace add theanshsonkar/xlake-plugin
    /plugin install xlake@xlake

Or from your shell:

    claude plugin marketplace add theanshsonkar/xlake-plugin
    claude plugin install xlake@xlake

Nothing else is needed: the plugin brings the MCP server with it.

## Only the server

    claude mcp add --transport http xlake https://api.xlake.site/mcp

In claude.ai, the desktop app or the mobile app, add `https://api.xlake.site/mcp` as a custom connector instead. Steps: https://xlake.site/claude

## More

- Website: https://xlake.site
- Privacy: https://xlake.site/privacy
- Terms: https://xlake.site/terms
- Support: https://xlake.site/support

Always confirm deadlines and eligibility on the organiser's official page before you apply.
