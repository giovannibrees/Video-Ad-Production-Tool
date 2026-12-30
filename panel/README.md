# UGC Studio panel

`studio.html` is a control panel for your ads. It runs inside Claude as a private artifact and reads your own Higgsfield
account: credits, presenters and voices.

- **Brief builder:** Claude fills in the brief from your files, you correct it, choose a presenter and a voice, and click
  **Send brief to Claude**.
- **Scripts:** Claude puts the scripts here. You read them side by side and click **Use this script**.
- **Scene feedback:** you say what to change per scene and click **Send feedback to Claude**.

Nothing is copied by hand. The panel saves to its own storage and Claude reads it from there. After you click a send button,
you type one short line in the chat, because a page can't start a chat message for you.

## Open it

Ask Claude, with Higgsfield connected:

> Open the UGC Studio control panel from github.com/giovannibrees/Video-Ad-Production-Tool as a private page for me. Follow
> panel/CLAUDE-GUIDE.md.

`CLAUDE-GUIDE.md` has the exact settings and the order of work.

## Good to know

- Presenter photos are built into the page, because a page in Claude can't load images from other sites. New presenters
  show their first letter.
- Voice samples open in a new tab.
- Outside Claude, or when you're signed out, the panel can't save. It then offers copy and download buttons instead.
- The cost on the right is an estimate. Claude shows the real cost before each step.
