# CHAD plugin for Claude Code, Codex, and Antigravity

CHAD shows your iPhone what each of your AI coding sessions is doing, and sends you a push notification when a session finishes or stops to wait for your answer. Start a task, switch to something else, and come back when your phone tells you it is done.

This plugin connects your coding agent to the CHAD server (`https://api.chadapp.link/mcp`). Updates reach the server in two ways, and both are first-class:

- **The agent itself** calls the `notify_user` tool at the start of a turn ("working") and at the end ("done" or "needs input"), with a short task name and summary.
- **Hooks** (Claude Code and Codex) call the same tool when you send a prompt, when the agent stops, and when it waits for your permission. They fire even when the agent forgets to call the tool or is blocked on a permission prompt. When Claude Code stops only to wait for work it started in the background (subagents, shell commands), the stop hook updates your phone without a notification instead of marking the session done. A shell command counts as a wait only when the agent says it is waiting, so a dev server you leave running does not hold back the done notification. If the agent already reported done while background work is still running, the done notification gets a note saying so. Hooks send no conversation text, only the status, the agent's name, and the folder you are working in.
- **Continue on your phone** (Claude Code). While [Remote Control](https://code.claude.com/docs/en/remote-control) is connected, a hook tells Claude the session's link (`https://claude.ai/code/session_…`) each time you send a prompt, and Claude passes it along with its updates. The app then shows an **Open** button with the Claude icon that opens the same session in the Claude app. Needs Claude Code 2.1.199 or later.

Hooks use the same MCP connection as the agent, so the server knows which updates come from the same session. When both report the same moment, you get one notification, and the agent's task name and summary fill in the hook's update. The same repository works as a plugin for Claude Code, Codex, and Google Antigravity.

## Requirements

- The CHAD app on your iPhone.
- In the app, sign in with Apple and turn on the connection with AI apps (Settings → Connect AI).
- When the agent asks you to sign in to **chad**, use the **same Apple ID** as in the app.

## Claude Code

```
/plugin marketplace add takutoez/chad-plugin
/plugin install chad@chad-marketplace
```

Then run `/mcp`, choose **chad**, and sign in. The hooks start working once **chad** is signed in (hooks never start a sign-in themselves).

## Codex

```
codex plugin marketplace add takutoez/chad-plugin
codex plugin add chad@chad-marketplace
codex mcp login chad
```

In the Codex app, you can also add the marketplace and install **CHAD** from the plugin directory.

To use the hooks, open `/hooks` in the CLI (or **Settings → Hooks** in the app), review the **chad** hooks, and trust them. Hooks need a recent Codex: tested with 0.172. Older versions such as 0.145 print a warning that they can't parse the hooks and fall back to the updates the agent sends itself.

## Antigravity

With the `agy` CLI:

```
agy plugin install https://github.com/takutoez/chad-plugin
```

With the Antigravity app only (no CLI), put this repository in the global plugins folder and restart the app:

```
git clone https://github.com/takutoez/chad-plugin ~/.gemini/config/plugins/chad
```

Then open **Customizations** → **Installed**, and under **MCP Servers** click **Authenticate** next to **chad**. Sign in in the browser, copy the authorization code, paste it into **Enter authorization code**, and click **Submit**. To update later, run `git -C ~/.gemini/config/plugins/chad pull`.

## What is sent

The plugin talks to one server, `https://api.chadapp.link`, and only through the `notify_user` tool. It does not read or send source code, files, or conversation history.

The agent sends:

- the status: working, done, or needs input
- a short task name and a one-sentence summary, written by the agent. It is told to leave out secrets and code
- the agent's name (for example "Claude Code") and the project name (repository or folder)

Hooks send no task name and none of what you or the agent wrote in the conversation. They send:

- the status and the agent's name
- the working folder's path. The server keeps only its last part (the folder name)
- the session's ID, a random ID the agent gives each conversation, so updates from a resumed session (`claude --resume`) stay together in the app
- when Claude Code waits for you or stops on an API error, the notice Claude Code itself shows, such as "Claude needs your permission to use Bash" or "API Error: Rate limit reached"
- when Claude Code stops, the types of background work still running (such as `subagent` or `shell`), never their descriptions or commands
- With Remote Control connected, a hook also gives Claude the session's `claude.ai/code` link, and Claude sends it so the app can reopen that session in the Claude app

The server deletes each update once the app receives it. If the app doesn't receive an update within 7 days, the server no longer delivers it and deletes it within 30 days. To remind you about updates you haven't opened and to keep the Lock Screen up to date, it keeps the task name and related details for up to about 24 hours. See the [Privacy Policy](https://chadapp.link/en/privacy) for details.

## Troubleshooting

- **No notifications:** run `/mcp` and check that **chad** is signed in with the same Apple ID as the app. Then check that notifications are allowed for CHAD in the iPhone's Settings.
- **"No iPhone is linked to this Apple ID yet" while signing in:** sign in to the CHAD app on your iPhone with the same Apple ID first, then connect again.
- **Anything else:** see the [setup guide](https://chadapp.link/en/setup) or [contact us](https://chadapp.link/en/contact).

## Uninstall

- Claude Code: `/plugin uninstall chad@chad-marketplace`
- Codex: `codex plugin remove chad@chad-marketplace`
- Antigravity: `agy plugin uninstall chad`, or delete `~/.gemini/config/plugins/chad` if you cloned it

To stop notifications from every AI app, turn off the connection in the CHAD app.

## Files

| Path | Used by |
| --- | --- |
| `.claude-plugin/`, `.mcp.json`, `hooks/hooks.json` | Claude Code |
| `.codex-plugin/`, `.agents/plugins/marketplace.json`, `.mcp.json`, `hooks/codex.json` | Codex |
| `.antigravity-plugin/`, `mcp_config.json`, `rules/AGENTS.md` | Antigravity |
| `assets/` | Codex and Antigravity (logo) |

---

## 日本語

CHAD は、AI のコーディング（Claude Code・Codex・Antigravity）の各セッションがいま何をしているかを iPhone に出し、作業が終わったときや返事を待って止まったときにプッシュ通知で知らせます。

1. iPhone の CHAD で「Apple でサインイン」をし、設定の「AI との連携」で連携をオンにする。
2. 使っている AI に、プラグインを入れる。Claude Code と Codex では、AI が自分で送る知らせに加えて、フックがプロンプトを送ったとき・止まったとき・許可を待つときに必ず知らせます（同じ場面は 1 回の通知にまとめます。フックは会話の文面を送りません）。
   - Claude Code: `/plugin marketplace add takutoez/chad-plugin` → `/plugin install chad@chad-marketplace` → `/mcp` で **chad** を選ぶ。
   - Codex: `codex plugin marketplace add takutoez/chad-plugin` → `codex plugin add chad@chad-marketplace` → `codex mcp login chad`。フックを使うには、`/hooks`（アプリでは「設定 → Hooks」）で chad のフックを信頼する（0.172 で確認）。
   - Antigravity: `agy plugin install https://github.com/takutoez/chad-plugin`。CLI が無ければ `git clone https://github.com/takutoez/chad-plugin ~/.gemini/config/plugins/chad` をしてアプリを開き直す。どちらも、そのあと **Customizations** → **Installed** → MCP Servers の **chad** で **Authenticate** を押し、ブラウザに出たコードを貼る。
3. サインインの画面で、アプリと**同じ Apple ID** でサインインする。

送り先は `https://api.chadapp.link` だけです。ソースコードやファイル、会話の履歴は送りません。

- AI が送るもの: 状態、作業名、一言の要約、AI の名前、プロジェクト（リポジトリやフォルダ）の名前。
- フックが送るもの: 状態、AI の名前、作業フォルダのパス（サーバーは最後のフォルダ名だけを残します）、会話ごとの ID（AI アプリが付ける、でたらめな文字列。開き直した会話の知らせを、アプリで 1 つにまとめるため）。
- Claude Code が許可を待つとき・API のエラーで止まったときは、Claude Code が画面に出す文言（「Claude needs your permission to use Bash」など）も送ります。
- Claude Code が止まったときは、まだ裏で動いている作業の種類（`subagent`・`shell` など。説明やコマンドは送りません）も送ります。待つために止まっただけなら、完了の通知を出さないためです。
- リモートコントロールが接続されているあいだは、そのセッションのリンク（`https://claude.ai/code/session_…`）も送ります。アプリの「開く」で、Claude アプリの同じセッションを開くためです（Claude Code 2.1.199 以降）。

サーバーは、アプリが受け取った知らせを消します。アプリが 7 日のあいだ受け取らなかった知らせは、もう届けず、30 日以内に消します。まだ見ていない知らせのリマインドとロック画面の表示のため、作業名などは最大で 24 時間ほど残します。詳しくは[プライバシーポリシー](https://chadapp.link/privacy)をご覧ください。
