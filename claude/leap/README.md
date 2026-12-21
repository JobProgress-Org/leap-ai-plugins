# Leap for Claude

Skills that help contractors and office teams work in their **Leap CRM** account with Claude.

## Skills

### document-builder

Builds or updates a reusable proposal, quote, contract or other document template in Leap from a sample PDF or
Word file. Use it when you ask Claude to "make a proposal template like this PDF", recreate a quote in Leap, or move
a Document Templates (1.0) proposal or merge group to Document Builder 2.0. It is for templates under
**Settings ▸ Templates**, not for filling in or sending a document on a job.

How it works:
- Claude reads your sample file, shows you the page plan, logo and brand colors, and asks a short round of setup
  questions before building.
- It builds the template in **your own Leap tab**, using **Claude in Chrome**, one page at a time.
- It **asks before every save, delete or page reset**. In Document Builder 2.0 it finishes as a **draft** and only makes
  a template live (Save and Close) when you say yes to that step. Document Templates 1.0 has no draft, so it tells
  you when a save makes a template available to your reps. It never sends a document.
- If Leap's editor has changed and no longer matches the skill, it stops and tells you, rather than guessing.

## Before you start

- **Claude in Chrome**, signed in to Leap in the same browser.
- A Leap login that can open **Settings ▸ Templates**.
- Claude's **code execution** turned on (Settings ▸ Capabilities), to read your sample PDF or Word file.

## What this plugin runs and sends

- No MCP servers, hooks, agents or background programs.
- Claude reads your sample file in its own code-execution sandbox (PDF and office tools).
- In your Leap tab, Claude clicks and types in the Document Builder and runs small JavaScript snippets that add
  content to the open editor (`skills/document-builder/references/helpers.md`). Saving always uses Leap's own Save
  buttons. Nothing is sent to any service other than Leap, in your own browser session.

## Support

Questions or problems: [Leap Help Center](https://help.leaptodigital.com), or contact Leap Support from inside Leap.
