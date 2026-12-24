---
author: Chiho Song
pubDatetime: 2026-12-24T21:00:00Z
title: "Raspberry Pi #1: Do You Need a Mac Mini for AI Agents?"
slug: raspberry-pi-vs-mac-mini-agents
featured: false
draft: false
tags:
  - raspberry-pi
  - ai-agents
  - claude-code
  - systemd
  - tmux
description: Everyone seems to be considering a Mac mini as an always-on machine for AI agents. I'm testing a Raspberry Pi 4 instead, with the systemd and tmux setup, memory use, honest pros and cons, and current prices.
lang: en
---

Everyone seems to be considering a Mac mini to run AI agents on. The usual reason is simple: you want a computer that stays on.

If staying on is the whole job, is a Raspberry Pi so bad? I wanted to test that. My guess going in was that a Mac mini doesn't mean much unless you run local models on it or need computer use.

This is an experiment in progress, not a verdict. Here is the setup, what broke, and what it costs.

---

## The Setup

- Raspberry Pi 4 Model B, 8 GB RAM, no swap, booting from a 32 GB SD card
- Ubuntu Server 26.04 (arm64), no desktop
- Claude Code in [Remote Control](https://code.claude.com/docs/en/remote-control) mode, driven from my phone
- SSH reachable only over my private Tailscale network
- Playwright with a headless browser, for web tasks

The model runs on Anthropic's servers, not on the Pi. The Pi only runs the agent process, its tools, git, and scripts. That is why a small board has a chance here.

---

## tmux Is Not a Process Supervisor

I started with the obvious approach: SSH in, open tmux, run Claude Code, detach.

That survives a dropped SSH connection, because the tmux server keeps the process alive. It does not survive a power loss. The Pi lost power, most likely because I pulled the plug myself, and when it came back Claude Code was gone. The tmux server is just another process, and nothing was set to start it again.

I still wanted tmux, so I can attach and see what the agent is doing. The answer was to have systemd own tmux:

```ini file="~/.config/systemd/user/claude-rc.service"
[Unit]
Description=Claude Code Remote Control (in tmux)
StartLimitIntervalSec=0

[Service]
Type=forking
WorkingDirectory=%h/projects
Environment="PATH=%h/.local/bin:/usr/local/bin:/usr/bin:/bin"
ExecStart=/usr/bin/tmux -L claude-rc -f /dev/null new-session -d -s claude-rc "exec claude remote-control --spawn same-dir"
Restart=always
RestartSec=15

[Install]
WantedBy=default.target
```

Claude Code wrote this with me directing it from my phone. A few details matter:

- **`Type=forking`** fits because `tmux new-session -d` starts a server in the background and exits. systemd then tracks the tmux server as the main process.
- **`-L claude-rc`** gives the service its own tmux server. Restarting it never touches my other sessions. The catch is that plain `tmux ls` won't show it.
- **`exec`** replaces the shell with `claude`, so no shell is left behind when it exits.
- **`StartLimitIntervalSec=0`** turns off the restart limit. If the network is down for an hour, systemd keeps trying.

systemd never watches `claude` directly. The restart works as a chain:

![When claude exits, the tmux pane closes, the last session ends, the tmux server exits, and systemd starts everything again after 15 seconds](/images/raspberry-pi-agent-restart.svg)

User services normally start at login. To start this one at boot, enable lingering for your user, then the service:

```bash
sudo loginctl enable-linger "$USER"
systemctl --user daemon-reload
systemctl --user enable --now claude-rc

# watch the agent; detach with Ctrl+b, then d
tmux -L claude-rc attach
```

### Does It Actually Recover?

- **Killed the process:** connected again within 45 seconds.
- **Rebooted the Pi:** connected again within a minute, with nobody logged in.

There is one gap. This only catches a process that _exits_. If `claude` hangs while still running, systemd sees nothing wrong. That would need a separate health check.

---

## How Much of the Pi Does It Use?

With five Claude Code sessions open, each with its own Playwright MCP server, `free -h` showed 1.9 GiB used out of 7.6 GiB, and 5.7 GiB still available.

| Process                     | Resident memory   |
| --------------------------- | ----------------- |
| `claude remote-control`     | about 111 MiB     |
| One Claude Code session     | about 219–289 MiB |
| Playwright MCP, per session | about 220 MiB     |

These numbers count shared memory more than once, so don't add them up. The Playwright row is the surprise: the browser tooling costs about as much as the agent.

One trap if you measure this yourself: `systemctl --user show claude-rc -p MemoryCurrent` reported under 5 MiB. That is only the tmux server. tmux starts its panes in a separate systemd scope, so the service's own number leaves out the agent.

---

## A First Real Job

The Pi's first scheduled job drafts posts for this blog. A systemd timer runs a script once a day. It picks a topic from a GitHub issue, runs Claude Code without a terminal, and opens a pull request.

```ini
[Timer]
OnCalendar=*-*-* 05:10:00 America/Chicago
Persistent=true
```

`Persistent=true` is the line that suits a Pi. If the machine was off at 5:10, the job runs after the next boot instead of being skipped.

The agent in that job gets no shell and no GitHub access. It can search the web and write files in two folders:

```bash
claude -p --setting-sources project --strict-mcp-config \
  --tools "Read,Glob,Grep,Write,Edit,WebSearch,WebFetch" \
  --allowedTools "WebSearch,WebFetch,Edit(/src/data/blog/**),Edit(/public/images/**)"
```

A plain script does the rest: it checks that only a new post and one diagram were added, commits, and opens the pull request. Nothing is published until I merge it. The first run took about a minute and a half. The draft still needed a few fixes in review.

---

## Pros and Cons

**Pros**

- **It's enough for simple work.** Scheduled jobs, web lookups, git, and scripts fit easily.
- **I can use it from anywhere.** I send work from my phone, and my Mac doesn't have to be on.
- **It's cheap to try.** I remember paying around ₩100,000 for mine. That's from memory, and you can't count on that price today.

**Cons**

- **You build the "always on" part yourself.** A Pi comes back after a power loss, but your agent doesn't until you set that up.
- **Big builds belong elsewhere.** They go to my Mac, so this works partly because I already own one.
- **No local models.** Running a useful one on a Pi 4 is too slow to be worth it.
- **No desktop apps.** Without a screen, an agent can drive a headless browser but not regular apps.

---

## Does the Price Make Up for It?

My bet was that the price gap covers all of those cons. So I checked what each option costs in the US right now, in December 2026.

![A bar chart of prices: Raspberry Pi 4 setup about 206 dollars, base Mac mini 779 dollars on sale and 899 dollars at list price](/images/raspberry-pi-vs-mac-mini-agents.svg)

| Raspberry Pi 4 setup | Price     |
| -------------------- | --------- |
| Pi 4, 8 GB           | $165      |
| 15W power supply     | $16       |
| 32 GB SD card        | about $25 |
| **Total**            | **$206**  |

The base Mac mini, with an M6 chip, 16 GB of RAM, and 256 GB of storage, lists at $899 and was selling for $779.

So the gap is still about $570 to $690. But it's smaller than it used to be. The Pi 4 with 8 GB is no longer the $75 board it was at launch. Memory prices pushed it to $165.

Electricity doesn't widen the gap much either. Raspberry Pi measured the Pi 4 board at 2.6 W idle. Apple lists the M6 Mac mini at 4 W.

---

## Where I Land for Now

- **A Pi makes sense** if the agent's model runs in the cloud, the work is light, and you have another computer for builds. It makes even more sense if there's already one in your drawer.
- **A Mac mini makes sense** if you want local models, computer use, or one machine that does everything.

For what I do, the price difference still covers the cons.

---

## Sources

- [Raspberry Pi 4 Model B 8GB at PiShop.us](https://www.pishop.us/product/raspberry-pi-4-model-b-8gb/): $165 (accessed December 2026)
- [Raspberry Pi power supply at SparkFun](https://www.sparkfun.com/raspberry-pi-wall-adapter-power-supply-5-1vdc-3-0a-15-3w-usb-c.html): $16 (accessed December 2026)
- [Raspberry Pi 32GB SD card at SparkFun](https://www.sparkfun.com/raspberry-pi-a2-class-sd-card-32gb.html): last listed at $24.95, now discontinued there (accessed December 2026)
- [XDA on Raspberry Pi 4 prices](https://www.xda-developers.com/old-raspberry-pi-4-sitting-in-your-drawer-is-worth-more-now/): $75 at launch, $165 now (October 2026)
- [MacRumors Mac mini roundup](https://www.macrumors.com/roundup/mac-mini/) and [AppleInsider price guide](https://prices.appleinsider.com/mac-mini-m6): $899 list, $779 sale price (accessed December 2026)
- [Raspberry Pi on low-power modes](https://www.raspberrypi.com/news/reducing-raspberry-pis-carbon-footprint-with-the-right-low-power-modes/) and [Apple on Mac mini power consumption](https://support.apple.com/103253): idle power
