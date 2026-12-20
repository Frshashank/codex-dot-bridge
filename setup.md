# Set up Codex Dot Bridge

This guide connects your ChatGPT **Dot** to Codex on your Mac. It takes about 15 minutes. You do 3 things in a browser, and setup (or a Codex agent) does the rest.

When you finish, you can:

- **Keep your usual Codex model** (for example GPT 6.3 Astra) and hand coding tasks to your Dot with the skill `$<name>-subagent`. Your model plans and reviews. Your Dot writes the code.
- **Or pick your Dot as the main model** in Codex.

This guide uses a Dot named **Nova**. Use your own Dot's name. Setup makes every other name from it:

| What | For a Dot named Nova | For a Dot named My Dot! |
|---|---|---|
| ChatGPT plugin name | `Nova Bridge` | `My Dot! Bridge` |
| Event name | `nova.task.queued` | `my-dot.task.queued` |
| Codex skill | `$nova-subagent` | `$my-dot-subagent` |
| Codex provider | `nova` | `my-dot` |
| Model in the Codex menu | `Nova (ChatGPT Dot)` | `My Dot! (ChatGPT Dot)` |

Two folders, easy to mix up:

- `~/codex-dot-bridge` holds the code you download.
- `~/.codex-dot-bridge` (with a dot, hidden) holds your own settings, key and history. Nothing in it is shared with anyone else's setup.

## What you need

- A Mac with the **ChatGPT app** installed and opened once. It includes Codex. Open Codex once too.
- **Python 3.9 or newer.** In Terminal, `python3 --version` shows it.
- A **ChatGPT plan with Dots** (Plus, Pro, or an eligible Business, Enterprise or Edu workspace) and a Dot. See [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot).
- Access to the **OpenAI Platform** for the same organization, with permission to create a tunnel.

Use your own accounts. Don't share a ChatGPT login or an API key.

## Step 1. Create a tunnel and its API key

**Why:** ChatGPT runs in the cloud and your Dot must reach the bridge on your Mac. An OpenAI tunnel connects them without opening a port on your Mac.

1. Go to [platform.openai.com → Settings → Organization → Tunnels](https://platform.openai.com/settings/organization/tunnels). Check that the right organization is selected (top left).
2. Click **Create tunnel**. Give it a name you will recognize, for example `Nova on my Mac`.
3. Link it to the ChatGPT workspace where your Dot lives. Save it.
4. Copy the **tunnel ID**. It starts with `tunnel_`.
5. Go to [API keys](https://platform.openai.com/api-keys) in the same organization. Click **Create new secret key**.
6. Name it, for example `Nova tunnel`. Choose **Restricted**, then set **Tunnels** to **Read + Use**. Leave everything else off.
7. Copy the **API key**. It starts with `sk-`. You see it only once, so keep it in your password manager.

**You now have:** a tunnel ID (`tunnel_…`) and an API key (`sk-…`).

If you can't see Tunnels or the permission: creating a tunnel needs **Tunnels Read + Manage** on your account, and the key needs **Tunnels Read + Use**. Ask your organization's admin.

## Step 2. Install the bridge

Choose one way.

### Option A: let a Codex agent do it (easiest)

Open Codex, start a new chat in any project (or **No Project**), keep your usual model, and paste this prompt. Replace the 3 values.

```text
Set up Codex Dot Bridge on this Mac and test it end to end.
Repo: https://github.com/shashank03-dev/codex-dot-bridge
Dot name: Nova
Tunnel ID: tunnel_REPLACE_ME
Tunnel API key: sk-REPLACE_ME
Follow "Instructions for the setup agent" in the repo's setup.md exactly.
Keep my Codex model, provider and current project unchanged.
When a step needs me in ChatGPT, tell me exactly what to do and wait until I say done.
At the end, give me a table of every check and its result, and tell me about any problem.
```

The agent installs everything, stops twice for you (steps 3 and 4 below), then runs a real test task and reports.

**About the key in chat:** a key that you paste into a chat stays in that chat's history. Use a key made only for this tunnel, as in step 1. After setup, you can [replace the key](#replace-the-api-key) and revoke the old one.

### Option B: run setup yourself in Terminal

```sh
git clone https://github.com/shashank03-dev/codex-dot-bridge ~/codex-dot-bridge
cd ~/codex-dot-bridge
python3 codex_dot_bridge.py setup
```

Setup asks for your Dot's name, the tunnel ID and the API key. You type the key at a hidden prompt, so nothing shows. Setup then:

- installs the bridge as a background service that starts with your Mac and listens only on `127.0.0.1`
- downloads OpenAI's `tunnel-client` and checks its SHA-256 before it uses it
- adds your Dot to Codex as a model provider, and adds the `$<name>-subagent` skill
- connects the tunnel and checks it

**You now have:** a running bridge, connected to the tunnel. Setup now waits for steps 3 and 4. Leave the window open.

Setup's own screen numbers its steps 1/6 to 6/6. Its step 5/6 is step 3 below (the plugin), and its step 6/6 is step 4 below (the subscriptions).

## Step 3. Add the plugin in ChatGPT

**Why:** the plugin gives your Dot the bridge's tools (get the task, run commands, ask you, finish).

1. In ChatGPT, open **Settings → Plugins → Add custom MCP server**.
2. **Name:** your Dot's name plus `Bridge`, for example `Nova Bridge`. Setup prints the exact name.
3. **Connection:** **Tunnel**. Pick the tunnel from step 1.
4. **Authentication:** **None**. The tunnel adds the bridge's secret header. Don't paste the API key here.
5. Click **Create as plugin**.
6. Open the plugin's settings and set **Permission** to **Allow all**, so tasks don't stop to ask you in ChatGPT. Do this only for a Dot you trust to run commands and change files on your Mac.

**You now have:** a plugin that reaches your Mac. Setup (or `doctor`) shows `✓ ChatGPT reached the bridge` once your Dot or ChatGPT calls it. If the plugin already existed, click **Refresh tools** on it.

## Step 4. Subscribe your Dot

**Why:** your Dot works on a task when the bridge sends it an event. A subscription tells ChatGPT to deliver those events to your Dot. The bridge uses 6 lanes, so 6 projects can run at once, and each lane needs its own subscription.

1. Open a chat with your Dot in ChatGPT. Turn on the plugin from step 3 in that chat.
2. Paste the **subscription message** that setup printed (Option B also copied it to your clipboard). It asks your Dot to subscribe 6 times, once per lane, and to save a standing rule.
3. Send it once. Your Dot answers that it subscribed.

Lost the message? Run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor`. It prints the message again next to the missing subscriptions.

**You now have:** a Dot that picks up tasks from Codex. In Option A, tell the agent "done" now.

## Step 5. Check and test

```sh
python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor
```

Every line should show `✓`: bridge running, Codex provider, tunnel client, tunnel ID and key saved, tunnel connected, ChatGPT reached the bridge, subscribed lanes 1 to 6. If a line shows `✗`, it says how to fix it. Fix the first one, then run `doctor` again.

Then give your Dot a real task. In a Codex chat in a test project, with your usual model, send:

```text
$nova-subagent Create test_bridge_demo.py with one unittest that checks 7 + 5 equals 12, run python3 -m unittest test_bridge_demo, and report the exit code and the output.
```

Your model starts the task on your Dot, waits, and reports `Ran 1 test … OK`. The first task takes 10 seconds to 2 minutes to start (that's ChatGPT's event delivery). A follow-up in the same project within 10 minutes starts in seconds.

## How to use it

**Keep your model and delegate (recommended).** Name your Dot or the skill in a normal prompt:

```text
$nova-subagent Fix the failing tests in api/. Run pytest api/ until it passes, then tell me what changed.
```

```text
Use $nova-subagent for these 3 tasks at the same time, each in its own git worktree:
1. ...
2. ...
3. ...
Review each result when it finishes and tell me which ones are ready.
```

Your model starts each task with `delegate`, then waits with one blocking `wait` command that costs it almost no tokens. When a task finishes, it reviews the result and sends fixes back to your Dot. Your Dot works in Codex's `workspace-write` sandbox: it can change files in the project folder but has no network and can't make git commits, so your model commits after its review. With Codex's default permissions, Codex asks you to approve each `delegate` and `wait` command, because they start or read work outside the sandbox. The approval card can also always allow them.

**Or use your Dot as the main model.** In Codex: **Settings → Model Providers & Gateways → Nova → Set as current provider → Restart**, then pick `Nova (ChatGPT Dot)` in the model menu. Your Dot gets every message, asks questions as question cards, and streams its progress. To go back, select your usual provider and restart.

**Choose your Dot's subagent model (optional).** Add a line to `~/.codex-dot-bridge/config.json`, for example `"subagent": "GPT-6.2 Astra, Max effort"`, then run setup again. The bridge tells your Dot to start its subagent with that model and effort. Only your Dot can confirm what it used.

## Instructions for the setup agent

You are a Codex agent and the user asked you to set up Codex Dot Bridge with the prompt from Option A. Do these steps in order. After each step, check its result before you go on. Never print, echo or log the API key, and never put it in a command line.

Run every `codex_dot_bridge.py` command (`setup`, `doctor`, `status`, `delegate`, `wait`, `cancel`) outside the Codex sandbox, and ask the user to approve it. Inside the sandbox the network is off: `doctor` then shows `✗` on a healthy install, and setup can't install anything.

1. **Check for an existing install.** Run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor` if that file exists. If `~/Library/LaunchAgents/local.codex-dot-bridge.plist` exists, read its `CODEX_DOT_BRIDGE_HOME`. A Mac user can run only one bridge. If a working install for a different Dot exists, ask the user before you replace it. If it is for the same Dot and every `doctor` line shows `✓`, skip to step 7.
2. **Get the code.** If `~/codex-dot-bridge` is a clone of the repo, run `git -C ~/codex-dot-bridge pull`. Otherwise run `git clone https://github.com/shashank03-dev/codex-dot-bridge ~/codex-dot-bridge`.
3. **Store the key for setup.** Write the API key with your file tool to `~/.codex-dot-bridge-setup-key` (one line, the key only). Then run `chmod 600 ~/.codex-dot-bridge-setup-key`.
4. **Run setup.** Run this outside the sandbox (it installs a launch agent and edits `~/.codex/config.toml`), with the user's values quoted:
   `cd ~/codex-dot-bridge && python3 codex_dot_bridge.py setup --name "<Dot name>" --tunnel-id "<tunnel ID>" --key-file ~/.codex-dot-bridge-setup-key`
   Then delete the key file: `rm -f ~/.codex-dot-bridge-setup-key`. Setup has stored its own copy in `~/.codex-dot-bridge/secrets` (mode 600). Steps 1 to 4 of setup must show `✓`. Exit code 1 is normal here, because the plugin and the subscriptions are not done yet. If the tunnel didn't connect, report the error that setup printed and stop.
5. **Plugin (needs the user).** Give the user step 3 of this guide with the exact plugin name and tunnel ID from setup's output. Wait until they say done. Then run `doctor` and check `✓ ChatGPT reached the bridge`. If it is still `✗`, ask them to open a chat with their Dot, turn on the plugin, and ask the Dot to call the plugin's `list_tasks` tool. Then check again.
6. **Subscriptions (needs the user).** Copy the exact subscription message from setup's output (or from `doctor`) into your reply. Tell the user to send it once in a chat with their Dot, with the plugin turned on. Wait until they say done. Run `doctor` until every line shows `✓`.
7. **Real test.** Make a test repo: `mkdir -p /tmp/cdb-test && git -C /tmp/cdb-test init -q`. Start a task on the Dot (outside the sandbox):

   ```sh
   python3 ~/.codex-dot-bridge/codex_dot_bridge.py delegate --cwd /tmp/cdb-test <<'END_OF_TASK'
   Create test_bridge_demo.py with one unittest that checks 7 + 5 equals 12. Run python3 -m unittest test_bridge_demo and report the exit code and output.
   END_OF_TASK
   ```

   It prints a task ID. Run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py wait <task ID>` with a timeout of at least 25 minutes. Check that it reports `done`, then run `python3 -m unittest test_bridge_demo` in `/tmp/cdb-test` yourself and compare.
8. **Follow-up test.** Start a second task in the same folder with the task "Run python3 -m unittest test_bridge_demo again without changing any file, and report the output." and `wait` for its ID. It should start within seconds, because the Dot's run is still open for that project.
9. **Report.** Give a table: each `doctor` line, the test task, the follow-up and how long each took to start. Name the skill (`$<provider>-subagent`) and the model name in Codex. If anything failed, give the first failure, what you tried, and the fix. Tell the user that the key was in this chat, and how to [replace it](#replace-the-api-key). Don't change the user's Codex provider or model.

## Replace the API key

1. Create a new key as in step 1.
2. In Terminal, run the command below with your tunnel ID (it starts with `tunnel_`; find it on the Tunnels page or in `~/.codex-dot-bridge/config.json`). Paste the new key at the hidden prompt:

```sh
python3 ~/.codex-dot-bridge/codex_dot_bridge.py connect tunnel_REPLACE_ME
python3 ~/.codex-dot-bridge/codex_dot_bridge.py doctor
```

3. When `doctor` shows `✓ Tunnel connected`, revoke the old key in [API keys](https://platform.openai.com/api-keys).

## Update or remove

- **Update:** `cd ~/codex-dot-bridge && git pull && python3 codex_dot_bridge.py setup`. Setup skips the steps that are already done. It restarts the bridge, so run it when no task is running.
- **Remove:** if your Dot is the selected provider or model in Codex, switch back first. Then run `python3 ~/.codex-dot-bridge/codex_dot_bridge.py uninstall`. It stops the bridge and removes the provider and the skill. Then delete `~/.codex-dot-bridge`, the ChatGPT plugin, the tunnel and the API key.

## If something goes wrong

| What you see | What to do |
|---|---|
| `✗ Tunnel connected` | Check the tunnel ID and that the key has Tunnels Read + Use. Run `connect` with the right values. |
| `✗ ChatGPT reached the bridge` | Check the plugin uses Tunnel and the right tunnel. Click **Refresh tools** on the plugin. |
| `✗ No subscription of its own for lanes …` | Send the message that `doctor` prints to your Dot, with the plugin turned on. |
| Codex says "got the task but didn't start within 10 min" | Open your Dot in ChatGPT and look at its latest run. It may have hit a limit or need the plugin turned on. |
| A follow-up takes as long as a new task | Your Dot didn't save the standing rule from the subscription message. Send that message again. |
