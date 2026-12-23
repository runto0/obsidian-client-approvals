# Two freelance follow-ups to try in your existing Obsidian vault

You can try either exercise in one daily note. No download or sign-up required. These are fictional examples. Keep real client details in your own private notes.

Open **Settings → Core plugins** and check that **Search** is on. Paste only the task lines into your daily note in Source mode. Open Search in the sidebar with **Ctrl+Shift+F** (Mac **Cmd+Shift+F**). Use a different code if you already use any of these.

## 1. Has the invoice actually been paid?

Jo says, “It’s with accounts.” You sent invoice 104 last week. You still need to know when the payment will arrive. Give the invoice its own code so an unrelated task for Jo stays out of this check.

```markdown
- [x] JO104 Send invoice 104
- [ ] JO104 Confirm payment received
- [ ] JO105 Send the next estimate
```

Search for `task-todo:JO104`. Expand the result. You should see **Confirm payment received**. The estimate is still open, but it has a different code.

**A follow-up you can adapt**

> Hi Jo, thanks for passing invoice 104 to accounts. Could you confirm the scheduled payment date, or let me know if they need anything else from me?

If Jo replies “Friday,” add a plain line below the payment task, such as `Tuesday — Jo expects payment Friday. Check Friday afternoon.` Leave the box open. Once you verify receipt, tick it in the original note. Search again. JO104 should be empty and `task-todo:JO105` should still find the estimate.

**Need the history?** Try `task-done:JO104` after payment. Both completed steps should appear. Use your billing records to verify payment. Obsidian only knows what you tick.

## 2. Can we add a mobile version?

You agreed to deliver a desktop mockup on Thursday. A client asks for a mobile version on the same call. Keep the original delivery visible while you clarify the extra work.

```markdown
- [ ] PX41 Deliver desktop mockup Thursday
- [x] PX42 Send mobile quote
- [ ] PX42 Get fee and date approved
```

Search for `task-todo:PX42`. You should see one open decision. Keep the delivery under PX41 so you can review it separately.

> I can still send the desktop mockup Thursday. Would you like to add the mobile version for $150, delivered Monday? I’ll wait for your confirmation before starting it.

The price and dates are examples. If the client says “Sounds good, what day again?” keep the decision open. Once both terms are clear, tick the approval, note the agreed terms, and add this line to your next daily note.

```markdown
- [ ] PX42 Deliver mobile mockup Monday
```

Run the same search. The new delivery replaces the approval in the results, even across notes. If the client declines, change the open line to plain text recording that decision. Leave the original desktop task alone.

## Keep the search on a client page

Paste the entire block below, including the backticks, into a separate note in Source mode. Switch to **Reading view**. The example shows the mobile request. Replace PX42 with JO104 for the invoice exercise.

````markdown
```query
task-todo:PX42
```
````

- **Unexpected match?** Codes are text. PX420 can match PX42. Pick a distinctive code and use it on the same line as the checkbox.
- **Missing result?** Check the source note is included in Search and the box is still open. Expand the file in the results.
- **Need a reminder?** Set one in your calendar. The search has no timer.

[Search syntax in Obsidian Help](https://obsidian.md/help/plugins/search) · [Try the original four-note exercise](README.md)

I also make [Client Vault for Obsidian ($9 once)](https://1732031942640.gumroad.com/l/ncshnt?utm_source=github&utm_medium=guide&utm_campaign=client_work_03). It includes reusable client, project, meeting and action templates, plus two example clients. The exercises above work on their own.
