# claudex

Run OpenAI's GPT models inside Claude Code, Anthropic's coding app.

![claudex answering as gpt-6.2-astra inside Claude Code](demo.gif)

This is my own setup. It is two shell aliases on top of [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI), an open-source tool I did not write. CLIProxyAPI does the hard part. This repo shows how I wired it up, what worked and what broke.

## What it does

Claude Code normally talks to Anthropic's servers. You can point it at a different address with one environment variable. CLIProxyAPI runs on my laptop at that address, takes each request from Claude Code, and passes it to OpenAI using my ChatGPT sign-in. The answer comes back in the shape Claude Code expects.

So I type `claudex` and get the Claude Code app I already know, with a GPT model doing the thinking. I type `claude` and get the normal Claude setup, on its own login.

The two share one Claude Code folder for settings, plugins and session history. If you resume an ordinary Claude session under `claudex`, its earlier conversation goes to OpenAI.

```
claudex  ->  Claude Code  ->  CLIProxyAPI on 127.0.0.1:8317  ->  OpenAI (ChatGPT sign-in)
claude   ->  Claude Code  ->  Anthropic (normal login)
```

## Why I wanted it

My habits, rules files and tools all live in Claude Code. The best model changes every few months and it is not always Anthropic's. With this, trying a new OpenAI model in my usual app means changing a model name in one line.

## Set it up (macOS, Homebrew)

Tested on 2026-11-30 with CLIProxyAPI 7.2.70 and Claude Code 2.1.322. The paths below are for Homebrew on Apple silicon. Run `brew --prefix` and `which claude` if yours differ.

1. Install the proxy.

   ```bash
   brew install cliproxyapi
   ```

2. Edit `/opt/homebrew/etc/cliproxyapi.conf`. Keep the proxy on your own machine only, and make up a long random local key. Claude Code will send this key to the proxy. It is not an OpenAI key, but anyone who can read it can use the proxy through your ChatGPT sign-in, and it sits in this file and in `~/.zshrc`.

   The fields below are from my version 7 config. Homebrew now installs version 8, and its template names these settings differently, so set the matching fields in the template that ships with your version.

   ```yaml
   host: "127.0.0.1"
   port: 8317
   auth-dir: "~/.cli-proxy-api"
   api-keys:
     - "PUT-A-LONG-RANDOM-STRING-HERE"
   remote-management:
     allow-remote: false
   ```

3. Sign in with your ChatGPT account. A browser window opens.

   ```bash
   cliproxyapi --config /opt/homebrew/etc/cliproxyapi.conf --codex-login
   ```

4. Lock the sign-in file, start the proxy, and check it listens on `127.0.0.1` only.

   ```bash
   chmod 600 ~/.cli-proxy-api/*.json
   ```

   ```bash
   brew services start cliproxyapi
   ```

   ```bash
   lsof -nP -iTCP:8317 -sTCP:LISTEN
   ```

5. Add the aliases from [`claudex.zsh.example`](claudex.zsh.example) to `~/.zshrc`, with your local key and the model you want. Open a new terminal.

6. Test it.

   ```bash
   claudex -p "Which model are you?"
   ```

To see which model names your proxy lists. A listed model can still fail if your account has no access to it, so test with a real prompt:

```bash
curl -s -H "Authorization: Bearer YOUR-LOCAL-KEY" http://127.0.0.1:8317/v1/models
```

## What worked

- A one-line prompt through `claudex` came back labelled `gpt-6.2-astra`, both in the proxy's reply and in Claude Code's usage report. That is the label each tool reports. I have no independent way to prove which model answered.
- The older `gpt-5.6-sol` answered through the same proxy, so switching models is only a name change.
- My normal `claude` login kept working the whole time.

That is all I tested on the day I wrote this. I have not yet done a long session with tools on the new model.

## What broke

- **The sign-in expired and nothing told me.** I had not used claudex for a while. The proxy's ChatGPT sign-in was last refreshed on 26 August and expired on 5 September. Every model returned an authentication error until I ran the `--codex-login` step again.
- **The model name went stale.** The alias names the model twice, once for the main session and once for helpers. Mine still pointed at a model from two releases back.
- **It fails from inside another Claude Code session.** Running `claudex` in a terminal that was opened by Claude Code or the Claude desktop app gave `401 Invalid API key`. The same command in a fresh terminal works. My guess is that the terminal inherits the parent session's settings, but I have not pinned down which one.
- **The new sign-in file had looser permissions than the old one.** The login step wrote it as `644` inside a private folder, so I set it to `600` by hand.
- **Claude Code does not know the model.** It prints a warning that it does not recognize `gpt-6.2-astra` and assumes a 200k context window. It also turns off claude.ai connectors while the proxy key is set.
- **Some settings are inherited and untested.** The alias sets `ENABLE_TOOL_SEARCH=false` and `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY=3`. I set those when I first built this. I have not tested without them, and I have not confirmed the second one does anything.

This is unofficial. It depends on two companies' products that change often, so expect to fix it now and then.

## Credits

- **[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** does the real work here: it translates between Anthropic's API and OpenAI's and handles the ChatGPT sign-in. It is MIT-licensed and maintained by the router-for-me team, led by [luispater](https://github.com/luispater), with [many contributors](https://github.com/router-for-me/CLIProxyAPI/graphs/contributors). If this setup is useful to you, star their repo.
- **[Claude Code](https://claude.com/claude-code)** is Anthropic's app. The GPT models are OpenAI's.
- I set this up and wrote this page with AI help. Claude Code did the update and the testing with me, and OpenAI's Codex checked this README for mistakes.

My part is the aliases, the settings and the notes on what broke. They are under the MIT license in [LICENSE](LICENSE).
