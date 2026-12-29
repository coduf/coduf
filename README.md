<img src="banner.png" width="100%" alt="Coduf. The agent works in your project folder. You decide what it may do.">

# Coduf

Coduf is a Windows desktop app where an AI agent works inside a project folder on your computer. You describe a change. The agent reads the code, edits files and runs your tests, and you decide what it may do on its own. An Android app goes with it.

**[Download for Windows 10 and 11](https://coduf.com/download)** | [Android app](https://coduf.com/download) | [Pricing](https://coduf.com/pricing) | [Guides](https://coduf.com/resources)

New accounts get 10 free prompts. Paid plans start at $5 a month.

> This page describes desktop version 1.0.14. The download page still offers 1.0.13 until the next release is out, so a few items below may not be in the installer you get today.

## Windows desktop app

### Work with the agent

<img src="plan-approve.png" width="520" alt="A finished plan named Contact form with a Reject button and an Approve button">

- **Agent** starts on your request right away.
- **Plan** writes the steps first and changes no files until you approve.
- **Goal** agrees on a result with you, then keeps working until it gets there without asking for permission.
- Pick a model for each conversation and see what a request costs before you send it.
- Set how deeply the model thinks before it answers.
- Attach files and images, and edit an earlier message to try again.
- Ask for a new answer and keep the older versions.

### Stay in control

<img src="permission.png" width="680" alt="A question before a file edit, with the old and new line and buttons for Deny, Allow for this chat and Allow once">

- **Ask every time** stops before each file change and each command.
- **Accept edits** lets file changes through. Commands still ask.
- **Auto** stops for nothing. Keep it for work you can restore.
- See each file change as a diff in the Review panel and roll one back.
- A rollback restores files. It cannot undo what a command already did.

<img src="review-panel.png" width="460" alt="The Review panel with one changed file, its old and new line, and a button to roll the change back">

### Projects

- Each project is a folder on your computer, with its conversations beside it.
- Project instructions and project memory carry what matters into every new chat.
- A side panel holds your files, the changes, a browser and plugin views.
- Give a conversation its own Git worktree, then merge it back or bring in the project's latest commits.
- A setup command can prepare every new worktree, for example by installing dependencies.
- Rename, archive and search conversations.

### Larger and repeating jobs

<img src="subagents.png" width="560" alt="A main agent with two helpers, one finished checking links and one still checking forms">

- **Subagents** take parts of a job and work side by side. You see each one and can stop it.
- Write your own subagents, or start from a template: explorer, code reviewer, test runner, fixer, UI designer.
- **Scheduled tasks** run hourly, daily, weekly or on the days you choose while Coduf is open, and keep a run history.
- **Linked sessions** let conversations work together.

![A saved task named Morning summary that runs daily at 09:00 and asks before acting](scheduled-task.png)

### Tools

- Run terminal commands in the project folder.
- Open pages, click and fill in forms in a browser.
- **Computer use** works with other Windows apps.
- **Image generation** creates and edits pictures.
- **Voice** turns speech into text.
- **Devil Mode** applies patches automatically and keeps backups.

### Extend it

- Install plugins and review what each one may do before it runs.
- Add skills from the store or write your own.
- Connect MCP servers, such as GitHub, Notion, Playwright and Context7. The exact command is shown before anything is saved.
- Bring MCP servers and skills over from Claude Code, Codex and opencode.

### Make it yours

- Light, dark and system themes, fonts, sizes and keyboard shortcuts.
- Hide the window and keep the Coduf mascot on your desktop. You can write or talk to it there.
- Nine interface languages: English, Turkish, German, Spanish, French, Portuguese (Brazil), Korean, and Simplified and Traditional Chinese.
- See your remaining prompts, usage, signed-in devices and security alerts in the app.

### Link your phone

- Scan a code to link up to three phones, and approve each one on the computer.
- A banner shows when a phone is in control or watching the screen, with a button to stop it.

## Android app

### In the app today

- Chat with the models in your plan. Chats from the web, the desktop app and the phone share one history.
- See the cost of each model and the prompts you have left.
- Send text and code files.
- Dictate a message and have replies read aloud.
- Edit a message, regenerate a reply, move between versions and share a chat.
- Search, pin and rename chats, and read the last ones without a connection.
- Write personal instructions the model keeps in mind.
- Choose Coduf as the phone's digital assistant.
- Light and dark themes, in English and Turkish.

### Your computer from the phone

These need desktop version 1.0.14.

- Send a task to a project on your computer and follow it.
- Allow or deny what the agent asks for.
- Watch the computer's screen, and stop a task.

### In testing, not in the download yet

- Send a photo with your question.
- A mascot over other apps that can open an app, set an alarm or timer, show a place on the map and prepare a call or message.
- Replies that keep arriving while you use another app, with a notice when they are ready.
- Search inside every message.
- Updates installed from the app after its signature is checked.
- **Devil Mode for the phone:** Coduf uses the phone itself for a job you give it. It never reads banking, wallet or password apps, and asks before paying, sending or deleting.

## What each plan includes

| | Starter | Plus | Pro Studio | Max |
|---|---|---|---|---|
| Price a month | $5 | $10 | $20 | $50 |
| Prompts a month | 200 | 500 | 1,200 | 3,500 |
| Model choice, code changes, terminal, browser | Yes | Yes | Yes | Yes |
| Plugins, skills, MCP tools, project memory | Yes | Yes | Yes | Yes |
| Worktrees, linked sessions, computer use | Yes | Yes | Yes | Yes |
| Automatic model choice | | Yes | Yes | Yes |
| Subagents, scheduled tasks, voice, images | | Yes | Yes | Yes |
| Full autonomy and Devil Mode | | | Yes | Yes |
| Advanced analytics and exports | | | Yes | Yes |
| Dufi, the assistant on coduf.com | | | 100 requests | 300 requests |
| API access | | | | Yes |

The [pricing page](https://coduf.com/pricing) has the current numbers.

## Where your code goes

Your project stays in its folder. When you send a message, that message and the code needed for it go through Coduf to the provider of the model you chose. [The full explanation](https://coduf.com/resources/security-and-privacy) covers what is sent and what is kept.

## Good to know

- There is no macOS or Linux version today.
- The Windows installer is not code-signed yet, so Windows may show a warning. The download page lists the file's SHA-256 so you can check it first.
- AI models make mistakes. [Review the code](https://coduf.com/resources/review-ai-generated-code) before you keep it.

## Start here

- [Install Coduf and finish your first task](https://coduf.com/resources/getting-started)
- [Choose a permission mode](https://coduf.com/resources/ai-agent-permissions)
- [Agree on a plan before any code is written](https://coduf.com/resources/plan-before-coding)
- [Undo changes an AI agent made](https://coduf.com/resources/undo-ai-code-changes)
- [Check Coduf for yourself before you pay](https://coduf.com/resources/product-verification)

Questions and problem reports go to [contact and support](https://coduf.com/resources/contact-and-support).
