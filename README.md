# Track client approvals in Obsidian

**The draft went out. Did the client approve it?** Keep those two tasks separate in your daily note. Before a call, open that client's page to see the unfinished work across your notes.

**Try it in your browser.** [Check off a poster proof for Nina](https://client-vault-practice.grownturnip10.chatgpt.site/?via=github) and see what’s left on her call card. Jo’s logo task stays open. You can copy the client update or download a single Markdown note. No email or checkout. [Use the text version on GitHub](Freelance-workflows.md#3-what-is-still-open-for-nina).

The original Finn and Jo exercise below uses four Markdown files, two fictional clients and Obsidian’s built-in Search. No community plugins or sign-up required. [Watch the 33-second walkthrough](https://youtu.be/R9itICnaDeE).

**Already have a vault?** Try [three free exercises for invoices, extra requests and client updates](Freelance-workflows.md) in your own daily notes. You can copy the examples straight from GitHub.

## Try it with Finn and Jo

1. On GitHub, choose **Code → Download ZIP** and extract it. In Obsidian, choose **Open folder as vault** and select the folder containing Finn.md, Jo.md, Monday.md and README.md. Keep the example separate from your own notes.
2. Check **Settings → Core plugins → Search**. Open [Finn](Finn.md) in **Reading view**. Expand the search result for Monday to see both tasks.
3. In [Monday](Monday.md), check **Send first draft**. Reopen Finn. Only **Get cover approval** should remain. Open [Jo](Jo.md) and check that the invoice is still there.
4. When Finn picks a cover, tick **Get cover approval** in Monday. Uncheck both tasks to start over.

| In Monday | Finn’s open work | Jo’s open work |
| --- | --- | --- |
| Before sending | Send first draft, get cover approval | Send invoice |
| Draft sent | Get cover approval | Send invoice |
| Cover approved | None | Send invoice |

## Use it in an existing vault

Pick a distinctive client code. Put it on the same line as each checkbox for that client, anywhere in your notes. For example, type `- [ ] FI72 Ask for print dimensions` in today’s note. Paste the following block, including the backticks, into a separate client note in Source mode.

````markdown
```query
task-todo:FI72
```
````

Switch the client note to Reading view. You can repeat this in tomorrow’s daily note with another FI72 task. Check each box in its original note. The search only displays results and sends no reminders.

**Seeing the wrong task?** Search matches text, so a longer code containing FI72 can also match. Use distinct codes, change both the query and the tasks, and keep real client details out of public repositories. If you see plain text on GitHub, open the files in Obsidian to run the search.

[Obsidian Search reference](https://obsidian.md/help/plugins/search)

## Related resource

I also make [Client Vault for Obsidian ($9 once)](https://1732031942640.gumroad.com/l/ncshnt?utm_source=github&utm_medium=readme&utm_campaign=vault_approval_02). It connects client profiles, projects, meeting notes and action items with four reusable templates. Everything in this exercise works on its own.
