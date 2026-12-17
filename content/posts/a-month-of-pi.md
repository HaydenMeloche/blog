---
title: "A month of Pi"
date: "2026-12-16"
description: "What a month of using Pi, an open source coding agent harness, taught me about customizing my tools"
summary: "What a month of using Pi, an open source coding agent harness, taught me about customizing my tools"
---

Most of my work with LLMs happens in a terminal harness. Until a month ago that meant whatever the lab made, like Codex or Claude Code, but I'd read a lot about [Pi](https://pi.dev/) and decided to give it a try.

My desire to try to a third-party harness came down to a few reasons:
- I wanted a model-agnostic harness
- Better support for customization through plugins
- Learn more about harnesses by customizing them

The model-agnostic harness was the main driver recently. With a harness like Pi, I can have Opus 5.5 write code and Astra 6.3 review it. Customization and learning go hand in hand for me. When I can customize something heavily, I tend to learn more about it out of pure enjoyment. I landed on Pi because it's open source, very minimal out of the box, and lets you build it up with a large number of community plugins. It also has a simple API if you want to customize it further.

## Customization

The out-of-the-box experience of Pi is a bit underwhelming and I found myself very quickly wanting to add a few features. Pi provides the agent with basic tools such as reading, writing, editing and running commands but is missing common tool calls you may use such as web search, subagents and background scripts (monitors).

This might sound discouraging but building up your own harness is quite fun and rewarding. I took the approach of using basic Pi and adding extensions as I felt like I missed them. There are a lot of Pi community plugins, I've installed the following so far:

- [pi-web-access](https://www.npmjs.com/package/pi-web-access) for web search and fetching pages
- [pi-subagents](https://www.npmjs.com/package/pi-subagents) for running other agents, which is how I get one model to review another's work
- [pi-lsp](https://www.npmjs.com/package/@ian-pascoe/pi-lsp) for type errors and go-to-definition
- [pi-monitor](https://www.npmjs.com/package/@jordyvanvorselen/pi-monitor) for watching CI and long-running commands in the background
- [rpiv-ask-user-question](https://www.npmjs.com/package/@juicesharp/rpiv-ask-user-question) for multiple choice questions
- A few smaller ones for todos, scheduled prompts, searching old sessions and Datadog


### My own extensions

I've had a lot of fun building my own extensions for Pi too.

An extension is a TypeScript file that Pi loads straight from disk. I've made six so far:

- [prompt-suggest.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/prompt-suggest.ts) has Haiku guess my next reply and shows it greyed out in the input box, tab to accept
- [title.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/title.ts) has Haiku name each session and sets it as the terminal title
- [tool-rows.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/tool-rows.ts) shows each tool call as a single line with a checkmark and how long it took
- [welcome.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/welcome.ts) shows my branch and recent sessions when Pi starts
- [patch-lsp.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/patch-lsp.ts) makes LSP diagnostics run after the agent applies a patch
- [indicator.ts](https://github.com/HaydenMeloche/dotfiles/blob/master/home/.pi/agent/extensions/indicator.ts) is a custom spinner

Building these has been fun. Anytime something annoys me or I think it could be better, I look for a plugin or build my own, type `/reload` and try it out. The feedback loop is quick and enjoyable.

I've even started having my agent search previous sessions for repeated expensive or slow calls. The worst one was checking on a PR. The agent would chain `gh pr view`, `gh pr checks`, `gh run view --log-failed` and a few `gh api` calls, reading a lot of output it didn't need. So I wrote two GitHub tool calls and published them as [pi-github-glance](https://github.com/HaydenMeloche/pi-github-glance):

- `pr_glance` returns a PR's merge status, failing checks with the end of their logs, unresolved review threads and Codex/Bugbot status in one call
- `ci_glance` does the same for a single GitHub Actions run when there's no PR

In my benchmarks, `pr_glance` cut median answer time by 29% and tokens by 26% compared to using `gh` cli.


### Third-party support

One downside I've seen so far with Pi is its support for services like Slack or Google Docs. Claude can use Slack out of the box. Pi needs you to set up a Slack app and give it an API key. Same goes for Google Docs.

Pi doesn't have the same level of special treatment where there are "connectors" or proprietary ways of communicating with your tooling.

### Prompts and instructions

The rest of my setup is plain text. I have a global AGENTS.md with how I like to work. Then I have a system prompt file, which Pi supports, where I instruct the model to act a certain way within Pi. For example, I prefer the agent to lean towards using `ask_user_question` over providing a list of options, so I specify that in my system prompt.

## Final thoughts

I didn't expect how much fun I would have with Pi. It feels like building my own harness, not just configuring one (I'm not sponsored, I promise).

I do think people underestimate how important the harness is. We don't interface with models, we interface with harnesses and a model is only as good as its harness. With no `read` tool call, Claude wouldn't be able to read a file, which makes it much less useful for work. 


As an open source fan who loves customizing, I hope harnesses like Pi and OpenCode keep thriving and that labs don't cut them off. This is a big risk, as we've seen Anthropic go back and forth on their stance on 3rd party harnesses using Claude.

If you use Codex, Claude Code, Antigravity or something similar, I'd encourage you to try an open source harness. You might end up enjoying building your own. If you try Pi and want some inspiration, point your agent at [my config](https://github.com/HaydenMeloche/dotfiles/tree/master/home/.pi/agent).
