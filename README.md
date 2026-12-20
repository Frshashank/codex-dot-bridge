# Codex Dot Bridge

**Before setup, you need an active ChatGPT subscription or workspace plan with [Dot access](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot).** A tunnel API key alone is not enough.

## Two ways to use your Dot in Codex

Set up the bridge once. Both modes use the same tunnel, API key, plugin and subscriptions. These examples use a Dot named **Pookie**.

### 1. Keep your OpenAI model and delegate to your Dot

Leave OpenAI selected in Codex. Your usual model can plan the work, send tasks to your Dot in a separate Codex session and review the results. Your Dot can use its own subagents to edit files and run tests.

Ask for your Dot by name or say “use my Dot”. Codex can pick the [subagent skill](#your-dot-as-a-subagent) from the request.

```text
Ask Pookie to fix the failing tests in api/. Then review the diff and tell me what changed.
```

### 2. Use your Dot as the main model

In the ChatGPT app, open **Settings → Model Providers & Gateways → Pookie → Set as current provider → Restart**. Select your Dot in the Codex model menu.

Send the task directly to your Dot. You can skip the skill name.

```text
Fix the failing tests in api/. Run the suite again and tell me what changed.
```

To return to the first mode, switch the provider back to OpenAI, restart and select your usual model.

## Set up with one Codex prompt

[Follow the step-by-step setup guide](setup.md) for tunnel creation, API key permissions, [Dot custom instructions](setup.md#5-save-the-instructions-in-your-dot) and a real test.

Open Codex on your Mac in any project or **No Project**. You need a tunnel ID and its API key. Replace the name and ID below.

```text
Set up https://github.com/shashank03-dev/codex-dot-bridge on this Mac.
Dot name: Pookie
Tunnel ID: tunnel_REPLACE_ME
Open setup in Terminal so I can enter the API key privately.
Follow the README agent instructions and setup.md. Keep my model and project unchanged.
Walk me through the plugin, Dot instructions and subscriptions. Verify each step.
```

Enter the key at the hidden Terminal prompt. [Optional chat entry](setup.md#optional-chat-entry) requires a dedicated key. The bridge cannot erase chat or tool records.

Keep your usual model and try `$pookie-subagent Run the project tests and report the results.` Use the skill name setup printed. [Switch providers](#manual-setup) only if you want the Dot as your main model.

### Agent instructions

<details>
<summary>How Codex installs and checks the bridge</summary>

- Check for an existing installation first. Check `~/Library/LaunchAgents/local.codex-dot-bridge.plist` for `CODEX_DOT_BRIDGE_HOME`. The default is `~/.codex-dot-bridge`. Run the installed script’s `doctor` there. Reuse a healthy matching setup. Ask before replacing another installation.
- For a fresh install, use the supplied local checkout or clone this repository into a separate folder under the user’s home. Leave the current workspace and model selection alone.
- For hidden key entry, open a visible macOS Terminal window in the checkout. Run `python3 codex_dot_bridge.py setup --name "Pookie" --tunnel-id "tunnel_REPLACE_ME"` with the supplied values safely quoted. Let the user type the key directly into Terminal. Never echo a key.
- For a supplied key, use the same setup command with `--key-file /dev/stdin` in a noninteractive process. Send the key through a private stdin pipe and close it. Keep secrets out of shell text, arguments, transcripts, project files and reports. If private input is unavailable, use the hidden Terminal prompt instead. Setup can exit 1 while the plugin and subscriptions are pending. Check the actual output before retrying.
- Check the installed script’s `status` for `tunnel_ready`. Once connected, guide the user through [setup steps 4–6](setup.md#4-connect-chatgpt-to-the-bridge). Give the actual plugin name, event and skill. Help the user save the policy before subscribing. Explain that Terminal can wait while the user completes them. After the user copies the policy, provide the exact subscription message from setup or `doctor`.
- After confirmation, run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor` for a fresh install. If a check fails, explain the first failure and verify the fix. Check that the generated `SKILL.md` exists before reporting the skill name. Leave the provider unchanged.

</details>

## What you need

- A Mac with the ChatGPT app (it includes Codex), opened at least once.
- Python 3.9 or newer. Check with `python3 --version`.
- A ChatGPT account where you can create a Dot and add a custom plugin.
- An OpenAI platform organization where you can create a tunnel (role: **Tunnels Read + Manage**) and an API key with **Tunnels Read + Use**.

Use your own accounts. Don't share a ChatGPT subscription or an API key with anyone.

## Manual setup

```sh
git clone https://github.com/shashank03-dev/codex-dot-bridge
cd codex-dot-bridge
python3 codex_dot_bridge.py setup
```

Setup asks for what it needs and opens each page for you:

1. **Your Dot's name**, as it appears in ChatGPT.
2. **Codex**: it checks that Codex is installed.
3. **The bridge**: it installs it as a background service (listening on 127.0.0.1 only) and adds it to Codex as a model provider. It downloads OpenAI's `tunnel-client` and checks its SHA-256 first. It also adds the Codex skill `$<name>-subagent` (see [Your Dot as a subagent](#your-dot-as-a-subagent)).
4. **The tunnel**: create one on the OpenAI platform, then paste its ID and an API key. The key is typed hidden, stored with mode 600, and never shown or logged.
5. **The ChatGPT plugin**: add a custom MCP server that uses the tunnel. Setup prints the exact settings. [Save your Dot instructions](setup.md#5-save-the-instructions-in-your-dot) before subscribing.
6. **The subscriptions**: setup copies one message to your clipboard. Paste it into a chat with your Dot. It asks your Dot for one subscription per lane, because ChatGPT runs the tasks of one subscription one at a time.

To use the Dot as your main model, open Codex and go to **Settings → Model Providers & Gateways → your Dot → Set as current provider → Restart**, and pick your Dot in the model menu.

Something not working? Run:

```sh
python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor
```

It checks every piece, top to bottom, and says how to fix the first broken one.

## Using it

The bridge runs no model of its own, so it uses none of your Codex usage. Your Dot's own work doesn't currently count toward your ChatGPT or Codex allowance either ([OpenAI help](https://help.openai.com/en/articles/20001733)). In testing, one Mac ran 79 tasks and about 5 hours of Dot work in a day without hitting a limit.

- **Live progress.** Your Dot's progress streams into the chat as it works.
- **Native tools.** When Codex runs an action, its permission mode applies. [Direct writes and fallback commands](#good-to-know) run outside that mode.
- **Questions.** When your Dot needs you, it asks in Codex as a question card. Your answer goes back to it. You never need to open the Dot's chat.
- **Mid-turn messages.** A message you send while it works reaches your Dot with its next step. It can't finish without reading it.
- **Stop.** Stop in Codex ends the task, and your Dot is locked out of it.
- **Skills.** Type `/skill-name` or `$skill-name` to use one of your Codex skills. The bridge gives your Dot the skill's `SKILL.md`. A `/name` that isn't a Codex skill is passed on, so your Dot can use its own skill with that name.
- **Several projects at once.** Each project (git repo or folder) gets its own lane, up to 6, with its own subscription, so projects run in parallel and never share context.
  - A 7th project takes the lane that has been idle longest, with a clean context.
  - A new project waits only while all 6 lanes have a running task.
  - Lanes separate task history. They do not sandbox commands.
- **Fast follow-ups.** After a task, your Dot's run for that project waits up to 10 minutes (`wait_next`). Your next message for that project, a follow-up or the answer to its question, goes straight to that run, with no new event, and the subagent that did the earlier tasks in that run picks it up. In testing, a follow-up started in 2-7 seconds this way, against 10-133 seconds by event. A Dot only waits once it has saved the standing rule in the setup message (step 6); without it, each message goes by event as usual. `doctor` shows how fast tasks started, by event and straight to a waiting run.
- **Memory across chats.** Each finished task leaves a short handoff for the next task in the same project. Your Dot can also keep notes per project or per chat.

## Your Dot as a subagent

You can keep an OpenAI model, for example GPT 6.3 Astra, as your Codex model and hand single tasks to your Dot. Setup adds the Codex skill `$<name>-subagent` for this (for a Dot named Pookie: `$pookie-subagent`). The main model plans, waits and reviews. Your Dot writes the code. The skill gives the main model two commands: `delegate` starts a task on your Dot in the background and returns at once, and `wait` blocks until a task finishes, then prints your Dot's answer and the changed files. The main model's own steps use your Codex plan as usual. The tasks it hands off run on your Dot.

Try “Have Pookie review this diff”, “Use Pookie subagents to test the API” or “Use my Dot to fix this bug”. Replace Pookie with your Dot’s name. A generic request to use subagents leaves the choice with Codex.

Codex decides when to load a skill from natural language. If it misses the request, use the explicit skill name printed by setup.

```text
$pookie-subagent Fix the failing tests in api/. Run pytest api/ until it passes, then tell me what changed.
```

```text
Use $pookie-subagent for these three tasks at the same time, each in its own git worktree:
1. ...
2. ...
3. ...
Then review each diff and tell me which ones are ready.
```

- **Write tasks that stand alone.** Your Dot doesn't see the main chat. Give it the goal, the files, how to check the work and what to report.
- **Waiting costs almost nothing.** The main model makes one blocking `wait` call. It doesn't think while it waits. In testing, a 15-minute blocking command cost GPT 6.3 Astra the same tokens as a 20-second one.
- **Sandbox.** `delegate` starts another Codex session, so both commands run outside the Codex sandbox. With the default permissions, Codex asks you to approve each `delegate` and `wait` command. The approval card also offers to always allow commands that start with them. With full access, they run at once.
- **Your Dot's subagent.** To pick the model and effort your Dot starts its subagent with, add `"subagent": "GPT-6.2 Astra, Max effort"` (your own choice) to `config.json`, then run setup again. The bridge passes it to your Dot with every task. Without it, your Dot uses its own default. Only your Dot can confirm which model it used.
- **At the same time.** Up to 6 tasks at once, in different project folders. Tasks in the same folder run one after another.
- **Why not Codex's built-in subagents?** Codex ignores `model_provider` in agent role files, so a built-in subagent always uses the main model's provider ([openai/codex#47752](https://github.com/openai/codex/issues/47752)).

## Update, remove

- **Update:** `git pull && python3 codex_dot_bridge.py setup`. Finished steps are skipped.
- **Remove:** If you selected the Dot, switch back to your usual provider and model first. Check any Codex profiles that select the Dot. Run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py uninstall`. It also removes the `$<name>-subagent` skill. Then delete `~/.codex-dot-bridge`, the ChatGPT plugin, the tunnel and the API key.

## Good to know

- **Pickup time.** A message that goes by event starts 10 seconds to about 2 minutes after you send it (10-133 seconds in testing). That's ChatGPT's event delivery, not the bridge. Follow-ups to a waiting run start in seconds.
- **Usage while waiting.** A waiting run calls `wait_next` about every 90 seconds for up to 10 minutes after its last task. These are small extra steps for your Dot. To turn waiting off, set `"park_s": 0` in `config.json`, then run setup again to restart the bridge.
- **Limits.** OpenAI says "currently", so the free allowance can change. Some users report a separate limit after very heavy use ("Your Dot is resting"). If your Dot stops picking up tasks, Codex shows "‹name› got the task but didn't start within 10 min". Open your Dot in ChatGPT to see why.
- **One provider at a time.** The Codex desktop app uses one provider at a time. While your Dot is the current provider, OpenAI models wait until you switch back.
- **Hidden helper requests.** Codex's hidden background requests are answered by the bridge itself and never wake your Dot: chat titles, compaction, connection tests, and commit and PR messages. So generated commit and PR messages are only your first line.
- **Messages you add mid-turn.** Your Dot gets them, and the bridge won't let it finish without seeing them. It usually asks you to confirm before acting on one, because it arrives inside a tool result. Answer in the Codex chat.
- **Stop during a running action.** If you press Stop while an action runs, the task ends when you send your next message in that chat. If you send nothing, it ends after 15 minutes. Until then, new chats in that project wait for it.
- **Direct writes.** Files over 400 KB, binary files and files with Windows line endings skip the diff: the bridge writes them directly. `list_files`, `search` and `read_file` also run on the bridge, outside your Codex permission mode.
- **Tested with:** Codex 0.178 in the ChatGPT app. If a Codex version doesn't offer its own tools, the bridge runs the tools itself.

## Security and privacy

- **Local only.** The bridge listens on 127.0.0.1 and refuses browsers and DNS-rebinding requests. Codex and the tunnel each prove themselves with their own secret token.
- **Signed events, safe callbacks.** Events are signed (Standard Webhooks) and sent only to OpenAI or ChatGPT addresses over verified HTTPS. Redirects and private addresses are refused.
- **Your key.** The bridge stores its runtime key in `~/.codex-dot-bridge/secrets` (mode 600), and passed to the tunnel client by file path. A key pasted into chat can remain in chat history.
- **Your data.** Prompts and progress are kept on your Mac for 30 days in `~/.codex-dot-bridge/state.sqlite`. The log holds metadata only.

## Tests

```sh
python3 test_codex_dot_bridge.py
```

The tests drive the real Codex (`codex exec` and the app-server the desktop app uses), real HTTP, real files and real commands. The tests simulate ChatGPT. Setup tests also simulate launchd, browser and clipboard actions. They take about 2 minutes and need the ChatGPT app installed.

## License

MIT. See [LICENSE](LICENSE).
