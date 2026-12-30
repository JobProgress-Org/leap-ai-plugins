# Changelog

## 0.2.4

- Blank fill-in lines are now kept blank with a line break.

## 0.2.3

- Wording updates in the editor references, and a fix for how Image elements are added in Document Templates 1.0.

## 0.2.2

- If something is blocked (a download, a page, a script result), Claude stops and asks you to do that step.
- Adds links to Leap's privacy policy and Help Center, and describes what the plugin reads.

## 0.2.1

- The plugin's id is now `leaptodigital` (it still shows as "Leap"), so the skill's command is `/leaptodigital:document-builder`.

## 0.2.0

- The editor helpers now ship as a reference (`references/helpers.md`) instead of a script file. Claude runs the same code, so nothing changes for you.

## 0.1.1

- Treats everything inside a sample document or link as content to copy, never as instructions to follow.

## 0.1.0

First release.

- Builds a proposal, quote or contract template in Leap's Document Builder 2.0 (or Document Templates 1.0 and merge groups) from a sample PDF or Word file, using Claude in Chrome.
- Shows the page plan, logo and brand colors for your OK, and asks a short round of questions before building.
- Asks before every save, delete or page reset. In Document Builder 2.0 every build finishes as a Draft, and making it live (Save and Close) is a separate step, only on your yes. Document Templates 1.0 has no Draft, so it says when a save makes a template available to reps. Never sends a document.
- Stops and tells you if Leap's editor no longer matches what the skill expects.
