# claudex

I run OpenAI's GPT models inside Claude Code, which is Anthropic's coding app. This is how I set it up.

![claudex answering as gpt-6.2-astra inside Claude Code](demo.gif)

I should say first that I did not build the clever part. An open-source tool called [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) does that. My part is two shell aliases on top of it and some notes on what went wrong.

## Why I did this

I'm a business owner, not an engineer, and everything I've built up with AI lives in Claude Code: my rules files, my tools, my habits. The best model keeps changing though, and it isn't always Anthropic's. I didn't want to move to a new app every time OpenAI ships something better, so I wanted to keep the app and change the model behind it.

With this I type `claudex` and get Claude Code with a GPT model answering. I type `claude` and get my normal Claude, on its own login.

## How it works

Claude Code normally sends its requests to Anthropic. You can tell it to send them to a different address. CLIProxyAPI runs on my laptop at that address, passes each request to OpenAI using my ChatGPT sign-in, and hands the answer back in the form Claude Code expects.

One thing to know before you try it. Both commands share the same Claude Code folder for settings, plugins and session history, so if you resume a normal Claude session under `claudex`, that earlier conversation goes to OpenAI.

## Setting it up

I'm on a Mac with Homebrew. I tested this on 2026-11-30 with CLIProxyAPI 7.2.70 and Claude Code 2.1.322. The paths are for Homebrew on Apple silicon, so run `brew --prefix` and `which claude` if yours are different.

Install the proxy:

```bash
brew install cliproxyapi
```

Then edit `/opt/homebrew/etc/cliproxyapi.conf`. Keep the proxy on your own machine and make up a long random key for it. Claude Code sends this key to the proxy. It is not an OpenAI key, but anyone who can read it can use the proxy through your ChatGPT sign-in, and it sits in this file and in your `~/.zshrc`.

```yaml
host: "127.0.0.1"
port: 8317
auth-dir: "~/.cli-proxy-api"
api-keys:
  - "PUT-A-LONG-RANDOM-STRING-HERE"
remote-management:
  allow-remote: false
```

These fields are from my version 7 config. Homebrew installs version 8 now and its template names the settings differently, so use the matching fields in the template that comes with your version.

Sign in with your ChatGPT account. A browser window opens:

```bash
cliproxyapi --config /opt/homebrew/etc/cliproxyapi.conf --codex-login
```

Lock the sign-in file, start the proxy, and check that it only listens on `127.0.0.1`:

```bash
chmod 600 ~/.cli-proxy-api/*.json
```

```bash
brew services start cliproxyapi
```

```bash
lsof -nP -iTCP:8317 -sTCP:LISTEN
```

Copy the aliases from [`claudex.zsh.example`](claudex.zsh.example) into `~/.zshrc`, put in your key and the model you want, and open a new terminal. Then try it:

```bash
claudex -p "Which model are you?"
```

This lists the model names your proxy knows about. A model can be on the list and still fail if your account has no access to it, so test with a real prompt.

```bash
curl -s -H "Authorization: Bearer YOUR-LOCAL-KEY" http://127.0.0.1:8317/v1/models
```

## What I tested

I sent a one-line prompt through `claudex` and the answer came back labelled `gpt-6.2-astra`, in the proxy's reply and in Claude Code's own usage report. That is what each tool reports, and I have no separate way to prove which model answered. The older `gpt-5.6-sol` answered through the same proxy too, so changing models was only a name change. My normal `claude` login kept working the whole time.

That is all I tested that day. I haven't done a long session with tools on the new model yet.

## What went wrong

The first thing was that it had stopped working and I didn't know. I hadn't used claudex for a while. The proxy's ChatGPT sign-in was last refreshed on 26 August and expired on 5 September, and after that every model returned an authentication error. Nothing told me. Running the `--codex-login` step again fixed it.

My alias was also out of date. It names the model twice, once for the main session and once for helpers, and mine still pointed at a model from two releases back.

It fails if I run it from inside another Claude Code session. In a terminal opened by Claude Code or the Claude desktop app, `claudex` gave me `401 Invalid API key`, and the same command in a fresh terminal worked. I think the terminal picks up settings from the session that opened it, but I haven't found which one.

The new sign-in file came out with looser permissions than the old one. The login step wrote it as `644` inside a private folder, so I set it to `600` by hand.

Claude Code doesn't know the model. It prints a warning that it does not recognize `gpt-6.2-astra` and assumes a 200k context window, and it turns off claude.ai connectors while the proxy key is set.

Two settings in my alias are ones I never went back to. It sets `ENABLE_TOOL_SEARCH=false` and `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY=3`. I added them when I first built this, I haven't tested without them, and I haven't confirmed the second one does anything.

All of this is unofficial and sits on top of two companies' products that change often, so I expect to be fixing it again.

## Credit

[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) is the reason this works. It translates between Anthropic's API and OpenAI's and handles the ChatGPT sign-in. It is MIT-licensed and maintained by the router-for-me team, led by [luispater](https://github.com/luispater), with [a lot of contributors](https://github.com/router-for-me/CLIProxyAPI/graphs/contributors). If you end up using this, please go and star their repo.

[Claude Code](https://claude.com/claude-code) is Anthropic's and the GPT models are OpenAI's.

I also had AI help with this page. Claude Code did the update and the testing with me, and OpenAI's Codex checked the write-up for mistakes.

The aliases and notes here are mine, under the MIT license in [LICENSE](LICENSE).
