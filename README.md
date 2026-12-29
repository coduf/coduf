# Coduf

Coduf is a Windows desktop app where an AI agent works inside a project folder on your computer. You describe a change. The agent reads the code, edits files and runs your tests, and you decide what it may do on its own.

**[Download for Windows 10 and 11](https://coduf.com/download)** | [Pricing](https://coduf.com/pricing) | [Guides](https://coduf.com/resources) | [coduf.com](https://coduf.com/)

New accounts get 10 free prompts. Paid plans start at $5 a month. The installer is not code-signed yet, so Windows may show a warning; the download page lists the file's SHA-256 so you can check it first.

## See each change before you keep it

<img src="review-panel.png" width="460" alt="The Review panel with one changed file, its old and new line, and a button to roll the change back">

Every file change appears as a diff, and you can roll one back from the Review panel. A rollback restores files. It cannot undo what a command already did, which is why commands can ask first.

- **Ask every time:** the agent stops before each file change and each command.
- **Accept edits:** file changes go through, commands still ask.
- **Auto:** nothing stops for approval. Keep it for work you can throw away or restore.
- **Plan mode:** the agent writes the change down and waits for your approval before any code is written.

[What each permission mode lets through](https://coduf.com/resources/ai-agent-permissions)

## Repeat a job on a schedule

![A saved task named Morning summary that runs daily at 09:00 and asks before acting](scheduled-task.png)

Save an instruction once and Coduf runs it hourly, daily or weekly while the app is open. Larger tasks can be split between subagents. Both are part of the higher plans.

## Where your code goes

Your project stays in its folder. When you send a message, that message and the code needed for it go through Coduf to the provider of the model you chose. [The full explanation](https://coduf.com/resources/security-and-privacy) covers what is sent and what is kept.

## Start here

- [Install Coduf and finish your first task](https://coduf.com/resources/getting-started)
- [Agree on a plan before any code is written](https://coduf.com/resources/plan-before-coding)
- [Undo changes an AI agent made](https://coduf.com/resources/undo-ai-code-changes)
- [Review AI-generated code in ten minutes](https://coduf.com/resources/review-ai-generated-code)
- [Check Coduf for yourself before you pay](https://coduf.com/resources/product-verification)

There is no macOS or Linux version today. Coduf is closed source, so this account holds no app code. Questions and problem reports go to [contact and support](https://coduf.com/resources/contact-and-support).
