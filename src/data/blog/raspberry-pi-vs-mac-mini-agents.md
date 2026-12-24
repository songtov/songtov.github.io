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
  - setup
description: Everyone seems to be considering a Mac mini as an always-on machine for AI agents. I'm testing whether a Raspberry Pi 4 is enough. Honest pros, cons, and current prices.
lang: en
---

Everyone seems to be considering a Mac mini to run AI agents on. The usual reason is simple: you want a computer that stays on.

If staying on is the whole job, is a Raspberry Pi so bad? I wanted to test that. My guess going in was that a Mac mini doesn't mean much unless you run local models on it or need computer use.

This is an experiment in progress, not a verdict. Here is what it looks like so far.

---

## The Setup

- A Raspberry Pi 4 with 8 GB of RAM, booting from a 32 GB SD card
- Ubuntu Server, with no desktop
- Claude Code, which I reach from my phone through [Remote Control](https://code.claude.com/docs/en/remote-control)
- My Mac for anything heavy

The model doesn't run on the Pi. It runs on Anthropic's servers, so the Pi only has to run Claude Code, git, and small scripts.

---

## Pros

**It's enough for simple work.** The Pi's first scheduled job was drafting a post for this blog: read a topic from a GitHub issue, check the sources, write the post, open a pull request. That took about a minute and a half. The draft still needed a review and a few fixes, but none of them were the Pi's fault.

**I can use it from anywhere.** I send work from my phone and the Pi does it. My Mac doesn't have to be on.

**It's cheap to try.** I remember paying around ₩100,000 for mine. That's from memory, and as you'll see below, you can't count on that price today.

---

## Cons

**"Always on" took work.** One day Claude Code was simply gone. I had it running in tmux, which survives a dropped connection but not a reboot, and the Pi had rebooted. Claude Code helped me fix it with a systemd service that starts Remote Control inside tmux at boot. We killed the process, and it was back within 45 seconds. Then I rebooted the Pi, and it was back within a minute.

**Mine shuts down, and I don't know why.** The logs stopped without a clean shutdown three times in one week. Temperature, disk space, and the voltage and SD card logs all looked fine. The power supply or the cable is the leading suspect, but nothing is proven yet. For a machine whose one job is to stay on, that's the biggest mark against it.

**Big builds belong elsewhere.** I don't plan to run them on a Pi 4. They go to my Mac, which also means this setup works partly because I already own one.

**No local models, no Mac apps.** Running a useful model on a Pi 4 is too slow to be worth it. And without a desktop, an agent can drive a headless browser but not regular apps.

---

## Does the Price Make Up for It?

I expected the price gap to cover all of those cons. So I checked what each option costs in the US right now, in December 2026.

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

For what I do, the price difference still covers the cons. The open question is the shutdowns. An always-on machine has to stay on, so the experiment isn't finished until those are explained.

---

## Sources

- [Raspberry Pi 4 Model B 8GB at PiShop.us](https://www.pishop.us/product/raspberry-pi-4-model-b-8gb/): $165 (accessed December 2026)
- [Raspberry Pi power supply at SparkFun](https://www.sparkfun.com/raspberry-pi-wall-adapter-power-supply-5-1vdc-3-0a-15-3w-usb-c.html): $16 (accessed December 2026)
- [Raspberry Pi 32GB SD card at SparkFun](https://www.sparkfun.com/raspberry-pi-a2-class-sd-card-32gb.html): last listed at $24.95, now discontinued there (accessed December 2026)
- [XDA on Raspberry Pi 4 prices](https://www.xda-developers.com/old-raspberry-pi-4-sitting-in-your-drawer-is-worth-more-now/): $75 at launch, $165 now (October 2026)
- [MacRumors Mac mini roundup](https://www.macrumors.com/roundup/mac-mini/) and [AppleInsider price guide](https://prices.appleinsider.com/mac-mini-m6): $899 list, $779 sale price (accessed December 2026)
- [Raspberry Pi on low-power modes](https://www.raspberrypi.com/news/reducing-raspberry-pis-carbon-footprint-with-the-right-low-power-modes/) and [Apple on Mac mini power consumption](https://support.apple.com/103253): idle power
