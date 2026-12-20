# Codex Dot Bridge

**Before setup, you need an active ChatGPT subscription or workspace plan with [Dot access](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot).** A tunnel API key alone is not enough.

Use your ChatGPT **Dot** inside **Codex** on your computer. Keep your usual Codex model and hand coding tasks to your Dot, or pick your Dot as the main model. The bridge runs on your computer and reaches your Dot through an OpenAI tunnel.

## Two ways to use your Dot in Codex

These examples use a Dot named **Nova**. Setup makes the names from your own Dot's name.

### 1. Keep your usual model and delegate to your Dot

Your usual model (for example GPT 6.3 Astra) plans the work, hands tasks to your Dot, waits, and reviews the results. Your Dot writes the code. Name your Dot or its skill in the prompt:

```text
$nova-subagent Fix the failing tests in api/. Run pytest api/ until it passes, then tell me what changed.
```

### 2. Use your Dot as the main model

On macOS, open Codex and select **Settings → Model Providers & Gateways → Nova → Set as current provider → Restart**, then pick `Nova (ChatGPT Dot)` in the model menu. Send tasks as usual. To go back, select your usual provider and restart.

On Linux or Windows through WSL2, use the command setup prints. For Nova, run `codex -m nova-dot -c 'model_provider="nova"'`. Exit that session to return to your usual provider.

## Set up

Follow **[setup.md](setup.md)**. It takes about 15 minutes: you create a tunnel and an API key, add a plugin in ChatGPT, and subscribe your Dot. Setup or a Codex agent does the rest. To let an agent do it, paste [this prompt](setup.md#option-a-let-a-codex-agent-do-it-easiest) into a Codex chat with your tunnel ID and API key. It installs, waits for your 2 ChatGPT steps, runs a real test and reports.

Your settings, keys and history stay in your own folder, `~/.codex-dot-bridge`.

## What you need

- **macOS** with the ChatGPT app, or **Linux** with Codex CLI, Git and a systemd user session. Open Codex once.
- **Windows** uses [Ubuntu in WSL2](setup.md#windows-through-wsl2). Run both Codex and the bridge inside Ubuntu. The Windows host integration still needs testing. Native PowerShell setup is unsupported.
- Python 3.9 or newer. Check with `python3 --version`.
- A ChatGPT account where you can create a Dot and add a custom plugin.
- An OpenAI platform organization where you can create a tunnel (role: **Tunnels Read + Manage**) and an API key with **Tunnels Read + Use**.

Use your own accounts. Don't share a ChatGPT subscription or an API key with anyone.

## What setup does

```sh
git clone https://github.com/shashank03-dev/codex-dot-bridge ~/codex-dot-bridge
cd ~/codex-dot-bridge
python3 codex_dot_bridge.py setup
```

Setup prints the steps. On macOS it also opens the setup pages. [setup.md](setup.md) explains each step in detail.

1. **Your Dot's name**, as it appears in ChatGPT.
2. **Codex**: it checks that `~/.codex` exists, so open Codex once before setup.
3. **The bridge**: it installs it as a background service (listening on 127.0.0.1 only) and adds it to Codex as a model provider. It downloads OpenAI's `tunnel-client` and checks its SHA-256 first. It also adds the Codex skill `$<name>-subagent` (see [Your Dot as a subagent](#your-dot-as-a-subagent)).
4. **The tunnel**: create one on the OpenAI platform, then paste its ID and an API key. The key is typed hidden, stored with mode 600, and never shown or logged.
5. **The ChatGPT plugin**: add a custom MCP server that uses the tunnel. Setup prints the exact settings.
6. **The subscriptions**: copy the message setup prints. On macOS setup also copies it to your clipboard. Paste it into a chat with your Dot. It asks your Dot for one subscription per lane, because ChatGPT runs the tasks of one subscription one at a time, and to save a standing rule that keeps follow-ups fast.

On macOS, to use the Dot as your main model, open Codex and go to **Settings → Model Providers & Gateways → your Dot → Set as current provider → Restart**, and pick your Dot in the model menu.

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
- **Fast follow-ups.** After a task, your Dot's run for that project waits up to 10 minutes (`wait_next`). Your next message for that project, a follow-up or the answer to its question, goes straight to that run, with no new event, and the subagent that did the earlier tasks in that run picks it up. In testing, a follow-up started in 2-7 seconds this way, against 10-133 seconds by event. A Dot only waits once it has saved the standing rule in the subscription message; without it, each message goes by event as usual. `doctor` shows how fast tasks started, by event and straight to a waiting run.
- **Memory across chats.** Each finished task leaves a short handoff for the next task in the same project. Your Dot can also keep notes per project or per chat.

## Your Dot as a subagent

You can keep an OpenAI model, for example GPT 6.3 Astra, as your Codex model and hand tasks to your Dot. Setup adds the Codex skill `$<name>-subagent` for this (for a Dot named Nova: `$nova-subagent`). The main model plans, waits and reviews. Your Dot writes the code. The skill gives the main model two commands: `delegate` starts a task on your Dot in the background and returns at once, and `wait` blocks until a task finishes, then prints your Dot's answer and the changed files. The main model's own steps use your Codex plan as usual. The tasks it hands off run on your Dot.

Try “Have Nova review this diff”, “Use Nova subagents to test the API” or “Use my Dot to fix this bug”. Replace Nova with your Dot’s name. A generic request to use subagents leaves the choice with Codex.

Codex decides when to load a skill from natural language. If it misses the request, use the explicit skill name printed by setup.

```text
$nova-subagent Fix the failing tests in api/. Run pytest api/ until it passes, then tell me what changed.
```

```text
Use $nova-subagent for these three tasks at the same time, each in its own git worktree:
1. ...
2. ...
3. ...
Then review each diff and tell me which ones are ready.
```

- **Write tasks that stand alone.** Your Dot doesn't see the main chat. Give it the goal, the files, how to check the work and what to report.
- **Waiting costs almost nothing.** The main model makes one blocking `wait` call. It doesn't think while it waits. In testing, a 15-minute blocking command cost GPT 6.3 Astra the same tokens as a 20-second one.
- **Sandbox.** `delegate` starts another Codex session, so `delegate`, `wait` and `cancel` run outside the Codex sandbox. The delegated task itself runs in Codex's `workspace-write` sandbox (changes only in its project folder, no network, no git commits) unless your `config.toml` sets `sandbox_mode`. The main model commits after its review. With the default permissions, Codex asks you to approve each `delegate` and `wait` command. The approval card also offers to always allow commands that start with them. With full access, they run at once.
- **Your Dot's subagent.** To pick the model and effort your Dot starts its subagent with, add `"subagent": "GPT-6.2 Astra, Max effort"` (your own choice) to `config.json`, then run setup again. The bridge passes it to your Dot with every task. Without it, your Dot uses its own default. Only your Dot can confirm which model it used.
- **At the same time.** Up to 6 tasks at once, in different project folders. Tasks in the same folder run one after another. The main model waits for its own task IDs, so two chats don't take each other's results.
- **Failures and questions.** `wait` reports a task as failed when the bridge can't run it or stops for more than a minute, and shows the end of its log. If your Dot asks a question, the main model answers it in a new task. `cancel <task ID>` stops a task.
- **Why not Codex's built-in subagents?** Codex ignores `model_provider` in agent role files, so a built-in subagent always uses the main model's provider ([openai/codex#47752](https://github.com/openai/codex/issues/47752)).

## Update, remove

- **Update:** `git pull && python3 codex_dot_bridge.py setup`. Finished steps are skipped, but setup restarts the bridge, which ends running tasks. Run it when no task is running.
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
- **Built on features OpenAI can change.** The bridge uses ChatGPT custom plugins, MCP events, OpenAI tunnels (`tunnel-client` 0.0.23) and Codex's custom model providers. A ChatGPT or Codex update can break it until the bridge is updated. Run `doctor` first when something stops working.
- **One bridge per user account.** Each computer user account runs one bridge, for one Dot.
- **Tested with:** Codex 0.178.0-alpha.5 in the Mac app and Ubuntu 24.04 CLI. If a Codex version doesn't offer its own tools, the bridge runs the tools itself.

## Security and privacy

- **Local only.** The bridge listens on 127.0.0.1 and refuses browsers and DNS-rebinding requests. Codex and the tunnel each prove themselves with their own secret token.
- **Signed events, safe callbacks.** Events are signed (Standard Webhooks) and sent only to OpenAI or ChatGPT addresses over verified HTTPS. Redirects and private addresses are refused.
- **Your key.** The bridge stores the tunnel key in `~/.codex-dot-bridge/secrets` (mode 600) and gives it to the tunnel client by file path, never on a command line or in a log. A key pasted into a chat stays in that chat's history.
- **What your Dot can reach.** Your Dot runs commands on your computer as your user, so treat it like any agent you let run commands. The bridge's own file tools refuse its secrets folder and Codex's `auth.json` and `config.toml`, but a command can read any file your user can.
- **Your data.** Tasks and their progress stay on your computer for 30 days in `~/.codex-dot-bridge/state.sqlite`. Project notes, task handoffs and delegated tasks (`~/.codex-dot-bridge/delegated`, with their text, answers and logs) stay until you delete them. The log holds metadata only.

## Tests

```sh
python3 test_codex_dot_bridge.py
```

The tests drive the real Codex (`codex exec` and the app-server the desktop app uses), real HTTP, real files and real commands. The tests simulate ChatGPT. Setup tests simulate service control, browser and clipboard actions. Install Codex, Git and OpenSSL first.

## License

MIT. See [LICENSE](LICENSE).

This is an independent project. OpenAI does not make, support or endorse it. ChatGPT, Codex and Dot are OpenAI's product names.
