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

## What this plugin runs, reads and sends

- No MCP servers, hooks, agents or background programs.
- **Your sample file:** Claude reads the PDF or Word file you attach or link to, in its own code-execution sandbox (PDF and
  office tools), to copy its wording, layout, logo and colors.
- **Your Leap account:** in your Leap tab, Claude clicks and types in the Document Builder and runs small JavaScript
  snippets that add content to the open editor (`skills/document-builder/references/helpers.md`). Saving always
  uses Leap's own Save buttons, and only after you say yes.
- **Your company's public pages, when you agree:** to fill in company details or quote customer reviews, Claude may
  read your company's website and its public review profiles (for example Google), and, after asking you, download
  images from your website (such as your logo) to use in the template.
- **An optional job test:** only if you say yes, on the job you name, Claude creates a test document, which shows
  that job's details (customer name, address, prices), and closes it without saving. If you ask to keep the document,
  Claude may also look at its homeowner's page. It never presses Accept or Reject there and never sends the document.
- What Claude reads (your sample, your Leap pages and any public pages) is processed by Claude in your conversation,
  as with anything else you share with Claude. The plugin sends nothing to any other service: the only changes it
  makes are in your own Leap account, in your own browser session.

## Privacy

The plugin stores nothing of its own. How Leap handles your data:
[Leap Privacy Policy](https://leaptodigital.com/privacy-policy).

## Support

Questions or problems: [Leap Help Center](https://help.leaptodigital.com), or contact Leap Support from inside Leap.
