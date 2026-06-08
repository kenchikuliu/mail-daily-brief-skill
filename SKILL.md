---
name: mail-daily-brief
description: Use when the user wants daily email triage, brief mailbox summaries, important-vs-ignorable classification, reply prioritization, or ongoing management of the user's HIT Shenzhen, Pengcheng Lab, and Outlook web mailboxes in the dedicated Chrome session.
---

# Mail Daily Brief

Manage these mailboxes in the dedicated Chrome session already configured on this machine:

- HIT Shenzhen webmail: `mail.hit.edu.cn`
- Pengcheng Lab webmail: `mail.pcl.ac.cn`
- Outlook webmail: `outlook.live.com` / `outlook.office.com`

## When to use

Use this skill when the user asks things like:

- `查邮件`
- `今天邮件怎么样`
- `看看讲啥了`
- `哪些要回`
- `帮我管理邮箱`
- `总结一下今天有哪些邮件`

## Workflow

1. Connect to the dedicated Chrome instance via CDP at `http://127.0.0.1:9222`.
2. Reuse the already logged-in browser tabs if present.
3. Default to incremental triage: report only mail that appears new since the last check.
4. Persist mailbox check state in `state/mail-state.json`.
5. Read the visible mailbox state without changing anything unless the user asks.
6. Prioritize mail in this order:
   - Advisor, school, lab, admin, finance, security, account recovery
   - Conference deadlines, reviews, rebuttals, submissions
   - Technical alerts tied to the user's active projects
   - Low-value newsletters, solicitations, spam
7. Return a short daily brief in Chinese.

## Incremental mode

Default behavior:

- If the user says `查邮件`, `看邮件`, or similar, report only mail not already covered in the most recent briefing.
- Use mailbox-visible fields such as sender, subject, date/time, and folder to identify already-seen items.
- After reporting, update `mail-state.json`.

Also keep reminding the user about older but still important mail that appears unresolved.

When to do a full scan:

- The user explicitly asks for `全部`, `完整`, `全量`, or `重新整理`
- The saved state is missing or obviously stale
- The mailbox layout changed and identifiers cannot be matched safely

## State file

Track per mailbox:

- `last_checked_at`
- `last_seen_items`
- `last_report_summary`
- `still_pending_items`

`last_seen_items` should store a compact list of mailbox-visible identifiers, for example:

- mailbox name
- folder
- sender
- subject
- displayed date/time

Keep the state compact. Store only enough to suppress repeat reporting and retain unresolved important items.

## Output format

Default to a short summary like:

`哈工大深圳`
- 新邮件 X 封
- 重要 Y 封
- 要处理：...

`鹏城实验室`
- 新邮件 X 封
- 重要 Y 封
- 要处理：...

`Outlook`
- 新邮件 X 封
- 重要 Y 封
- 要处理：...

`结论`
- 今天必须处理：...
- 仍需处理：...
- 可以忽略：...

If there is no clearly important mail, say so directly.

When nothing is new, say:

- `今天没有新的重要邮件`
- or `自上次查看后没有需要你处理的新邮件`

## Classification rules

Treat as important:

- Supervisor or committee feedback
- Graduation, extension, academic status, funding, reimbursement, official notices
- Security warnings, verification codes not initiated by the user, account problems
- Conference rebuttal/review deadlines that are still actionable
- Real build failures or service alerts for projects the user is actively maintaining

Treat as low priority unless the user says otherwise:

- Publisher marketing
- Journal solicitations
- Generic reviewer invitations
- Travel promotions
- Newsletter digests

Treat as suspicious:

- Repeated solicitations from unknown senders
- Verification-code mail the user did not request
- Messages already routed to spam/junk with clear solicitation patterns

## Reply support

This skill may also support reply workflows when the user asks:

- assess whether a mail needs a reply
- draft a Chinese or English reply
- produce a concise reply and a polite reply variant

Do not send any reply automatically unless the user explicitly asks to send it.

## Constraints

- Be concise by default.
- Do not send or draft replies unless the user asks.
- Do not mark, move, or delete mail unless the user asks.
- If login has expired, tell the user exactly which mailbox needs re-login.
- If automatic daily push is requested, explain that the skill handles the summary logic, but scheduled push needs a separate scheduler such as Windows Task Scheduler.
- Do not repeat old low-value mail in incremental mode unless the user asks for a full scan.
