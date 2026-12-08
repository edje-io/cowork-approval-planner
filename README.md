# Approval Planner for Microsoft 365 Copilot Cowork

A Cowork skill that cuts down the approval interruptions in a long task. Describe your task the way you normally would and add one line asking Cowork to use the Approval Planner. Cowork then works out which actions the task involves and orders the work so that:

- routine approvals come at the **start**, where you can allow each kind once for the rest of the task,
- risky actions (deletes, sharing, emails to addresses Cowork finds itself) are **held to the end** and shown together,
- messages to customers and senior leaders are **saved as drafts** for you to review and send,

and the middle of the task runs without interruptions.

The skill is based on hands-on tests of more than 100 Cowork actions (December 2026), published in [The Unofficial Guide to Copilot Approvals](https://edje.io/guides/copilot-approvals).

## Install

1. **Download the skill.** [Click here to download approval-planner.zip](https://github.com/edje-io/cowork-approval-planner/releases/latest/download/approval-planner.zip). It saves to your Downloads folder. Don't unzip it.
2. **Open Copilot.** Start the Microsoft 365 Copilot app and sign in with your work account.
3. **Go to Plugins.** In the left sidebar, select **Plugins**, then select the **Cowork** tab at the top.
4. **Add the skill.** Select **Add** (top right), then **Upload**.
5. **Choose the file.** In the **Upload a skill or plugin** window, select **choose a file**. Go to your Downloads folder, select **approval-planner.zip** and select **Open**. It uploads right away.
6. **Check it's there.** **approval-planner** now appears in the list under **Added**.

If you don't see **Upload** in step 4, your organization may not allow custom skills. Ask your Microsoft 365 admin.

## Use it

1. Select **New** to start a Cowork task.
2. Describe your task in your own words, then add this line at the end:

   > Use my approval planner skill to optimize the approvals.

   For example:

   > I'm kicking off our quarterly vendor review. The vendor contacts are in Documents/Vendors/vendor-list.docx. Email each of them asking for updated pricing and a current certificate of insurance by December 15, set up a folder for their responses, block two hours next Tuesday to review them, add a To Do reminder to chase anyone who hasn't replied, and write a status update for my director. Use my approval planner skill to optimize the approvals.

3. Cowork shows a short plan, then starts. Approve the cards that appear at the start. Where a card offers **Always allow** (labeled **Allow in this session** before December 2026; you may see either), choose the narrowest option (one recipient or one domain), never all sends. Despite the name, the allow ends with the task.
4. The middle of the task runs on its own. The held actions come together at the end, and drafts wait in your Outlook **Drafts** folder.

Only want the plan? Say "Use my approval planner skill to plan the approvals, but don't run anything yet."

## Remove or update

Under **Plugins > Cowork > Added**, select **...** next to approval-planner, then **Delete**. To update, delete it and install the new version with the steps above.

## License

MIT. See [LICENSE](LICENSE).
