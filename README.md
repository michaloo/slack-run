# slack-run

Run commands from Slack messages. Rules in a YAML file say which messages (mention, channel
message or DM; which channels and users; a regex) run which commands, and where the output goes.
It connects with Slack **Socket Mode**, an outbound WebSocket, so it needs no public URL.

Node 24+; TypeScript runs directly, with no build step.

## Simplest AI agent via Slack

Mention the bot and Claude Code answers, working in one project directory. `claude -p` runs it
headless; `--continue` resumes the latest conversation there, so every mention continues it.

```yaml
slack:
  appToken: ${SLACK_APP_TOKEN}
  botToken: ${SLACK_BOT_TOKEN}

rules:
  - name: claude
    on: { event: mention, users: [U0123456] }   # your Slack user id(s)
    steps:
      - run: claude -p --continue --permission-mode acceptEdits "{text}"
        cwd: /home/you/project
        timeout: 30m
```

`-p` can't ask for approvals, so tools that aren't allowed are refused. `acceptEdits` allows file
edits only; add `--allowedTools "Bash(npm test)"` for specific commands.

### Create the Slack app

1. [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From a manifest**,
   pick the workspace and paste [`examples/slack-app-manifest.yml`](examples/slack-app-manifest.yml).
2. **Basic Information → App-Level Tokens**: generate a token with `connections:write`. This is
   `SLACK_APP_TOKEN` (`xapp-…`).
3. **Install App**: install it to the workspace and copy the Bot User OAuth Token. This is
   `SLACK_BOT_TOKEN` (`xoxb-…`).
4. Invite the bot to the channels where you'll mention it (`/invite @slack-run`). Your user id,
   for `users:`, is under your Slack profile → ⋮ → **Copy member ID**.

### Run it

```sh
npm install
cp examples/claude.yaml slack-run.yaml            # set your user id and cwd
export SLACK_APP_TOKEN=xapp-… SLACK_BOT_TOKEN=xoxb-…
node src/main.ts check                            # validate the config
node src/main.ts simulate --text "what does this repo do?" --user U0123456 --channel C0123456   # dry run
node src/main.ts serve                            # connect to Slack
```

## Complete config example

```yaml
slack:
  appToken: ${SLACK_APP_TOKEN}    # ${VAR} is read from the environment
  botToken: ${SLACK_BOT_TOKEN}
state: state.json                 # per-thread captured values

rules:                            # the first rule that matches wins
  - name: deploy
    on:
      event: mention              # mention (default) | message | dm | any
      channels: [C0123456]        # optional
      users: [U0123456]           # required, unless you set anyone: true
      match: '^deploy (?<env>staging|prod)$'   # optional regex; named groups become variables
      thread: any                 # new | existing (has captured state) | any
    steps:                        # run in order; stops at the first non-zero exit
      - run: ./scripts/deploy.sh {env}         # or a list: [./scripts/deploy.sh, "{env}"]
        cwd: /srv/app
        timeout: 15m              # default 10m
        env: { TARGET: "{env}" }
        stdin: "{text}"           # optional
        capture: { release: '^release: (\S+)$' }   # remembered for this thread as {release}
    reply: last-step              # last-step (default) | all | none
    errors: post                  # post (default) | react (reaction only)
    reactions: { start: rocket, done: white_check_mark, error: x, exit3: hourglass }
```

## Config reference

**Variables**: `{text}` (the message without the bot mention), `{user}`, `{channel}`, `{ts}`,
`{thread}`, `{event}`, named regex groups, and values captured earlier in the same thread. They
are also exported to commands as `SLACK_TEXT`, `SLACK_USER`, and so on.

**Safety**: a command string is split into arguments first, and variables are substituted into
each argument afterwards. Commands run without a shell, so Slack text can't inject shell syntax.
Every rule must list `users` (or opt into `anyone: true`), because these commands run on your
machine.

**Other bots**: messages from bots are ignored, except bot users listed in `bots.users` (they
must also match a rule's `users`). `bots.perThread` (default 3) caps the runs bots can start in one
thread, so two bots can't keep answering each other.

```yaml
bots: { users: [U0BOTUSER], perThread: 3 }
```

**Threads**: runs in the same thread are serialised. Retried Slack deliveries are ignored. Long
replies are split into several messages.

## Examples

- `examples/claude.yaml`: the Claude Code agent above.
- `examples/simple.yaml`: a DM command and a channel deploy.
- `examples/casm.yaml`: casm coding agents, one per Slack thread. The first mention runs
  `casm run` and captures the agent id; follow-ups in the thread run `casm send {agent}`.
- `examples/slack-app-manifest.yml`: the Slack app (scopes, events, Socket Mode).
- `examples/slack-run.service`: a systemd user unit.

A Slack app spreads Socket Mode events across all its open connections. Use a separate Slack app
for slack-run instead of sharing one with another app or bot that also connects with Socket Mode.
