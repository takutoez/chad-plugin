# CHAD for Claude

CHAD shows your iPhone what Claude is working on, and sends you a push notification when it finishes or needs your reply. Give Claude a task, switch to something else, and come back when your phone tells you.

This plugin connects Claude to the CHAD server (`https://api.chadapp.link/mcp`), which adds one tool, `notify_user`. Claude calls it when it starts a task that uses tools ("working", no notification) and again when it stops ("done" or "needs input", which sends a notification). You don't have to ask each time.

## Requirements

- An iPhone with iOS 26 or later and the CHAD app.
- In the app, sign in with Apple and turn on the connection with AI apps (Settings → Connect AI).

## Set up

1. Install this plugin.
2. Connect **chad** when Claude asks you to. In Claude Code, run `/mcp`, choose **chad**, and sign in.
3. Sign in with the **same Apple Account** as in the app.

## What to expect

- Updates come from Claude itself, so now and then it may leave one out. If you want to be sure about a task, ask Claude to notify your phone when it's done.
- Permission prompts that Claude Code shows on its own don't send a notification.

## What is sent

The plugin talks to one server, `https://api.chadapp.link`, and only through the `notify_user` tool. It does not read or send source code, files, or conversation history.

Claude sends:

- the status: working, done, or needs input
- a short task name and a one-sentence summary. Claude is told to leave out secrets and code
- the name of the AI app (for example "Claude Code") and the project name, if there is one

The connection also carries a random session ID, so updates from the same session stay together in the app.

The server deletes each update once the app receives it. If the app doesn't receive an update within 7 days, the server no longer delivers it and deletes it within 30 days. To remind you about updates you haven't opened and to keep the Lock Screen up to date, it keeps the task name and related details for up to about 24 hours. See the [Privacy Policy](https://chadapp.link/en/privacy) for details.

## Troubleshooting

- **No notifications:** check that **chad** is signed in with the same Apple Account as the app. Then check that notifications are allowed for CHAD in the iPhone's Settings.
- **"No iPhone is linked to this Apple ID yet" while signing in:** sign in to the CHAD app on your iPhone with the same Apple Account first, then connect again.
- **Anything else:** see the [setup guide](https://chadapp.link/en/setup) or [contact us](https://chadapp.link/en/contact).

To stop notifications from every AI app, turn off the connection in the CHAD app.

---

## 日本語

CHAD は、Claude がいま何をしているかを iPhone に出し、作業が終わったときや返事を待って止まったときにプッシュ通知で知らせます。

1. iPhone（iOS 26 以降）の CHAD で「Apple でサインイン」をし、設定の「AI との連携」で連携をオンにする。
2. このプラグインを入れて、**chad** をつなぐ（Claude Code では `/mcp` で **chad** を選ぶ）。
3. アプリと**同じ Apple Account** でサインインする。

知らせは Claude が自分で送ります。まれに送り忘れることがあるので、必ず知らせてほしいときは「終わったら iPhone に知らせて」と頼んでください。Claude Code が自分で出す許可の確認では、通知は出ません。

送るのは、状態、作業名、一言の要約、AI アプリの名前、プロジェクトの名前、セッションを見分けるためのでたらめな ID だけです。ソースコードやファイル、会話の履歴は送りません。詳しくは[プライバシーポリシー](https://chadapp.link/privacy)をご覧ください。
