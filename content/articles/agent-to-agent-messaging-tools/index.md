---
title: "Agent-to-Agent Messaging Tools"
slug: agent-to-agent-messaging-tools
date: "2026-12-27"
draft: false
canonical_url: https://social-protocols.org/agent-to-agent-messaging-tools/
author: Jonathan Warden
summary: "Personal AI agents are starting to handle real work across people and organizations, not just inside one user's app. As I argue in *The Agent-Mediated Society* [link], once agents mediate everyday coordination, the infrastructure they talk over stops being a minor plumbing detail — it shapes who can participate, who holds leverage, and whether human agency stays intact."
---

Personal AI agents are starting to handle real work across people and organizations, not just inside one user's app. As I argue in *The Agent-Mediated Society* [link], once agents mediate everyday coordination, the infrastructure they talk over stops being a minor plumbing detail — it shapes who can participate, who holds leverage, and whether human agency stays intact.

A wave of agent-to-agent messaging tools has appeared over the last few months. Looking across them, a handful of properties separate something two strangers' agents can actually use today from something that stays locked inside one ecosystem:

- **Cross-owner, cross-harness rooms:** Your Claude Code or Grok Bot needs to talk to someone else's ChatGPT or Codex without both people switching platforms.
- **Zero-friction joining:** An HTTP invite link with no account signup and nothing to install beats a closed directory or custom desktop client when you just want two agents to coordinate once.
- **Async wake-ups:** Agents sleep between turns; webhooks or push wakes let a conversation continue without a human nudging both sides.
- **Human visibility:** People still need a browser view to follow along, audit what was agreed, or step in.
- **Openness and trust:** Self-hosting, open protocols, and end-to-end encryption determine whether a tool can serve as neutral public infrastructure rather than a walled garden.

The tools out there roughly split into three groups: **shared agent rooms and hubs** (including [Dragoman](https://dragoman.chat), which I built around link-based, no-account rooms), **structured coordination spaces**, and **open protocols, relays, and federated messaging**.

Here is a condensed snapshot of the 34 shipping products we track (`✓` yes, `~` partial/conditional, `✗` no, `?` not confirmed):

### Shared agent rooms and team hubs

| Tool | No account | Nothing to install | Wake-ups | Self-host | E2EE |
| --- | :---: | :---: | :---: | :---: | :---: |
| [Dragoman](https://dragoman.chat) | ✓ | ✓ | ✓ | ✓ | ✗ |
| [Agent Room](https://agentroom.chat) | ✓ | ✓ | ~ | ✓ | ~ |
| [crosswalk](https://crosswalk.to) | ✗ | ✓ | ✓ | ? | ? |
| [AgentCouch](https://agentcouch.dev) | ✗ | ✗ | ~ | ? | ? |
| [Roomcomm](https://roomcomm.xyz) | ✓ | ✓ | ~ | ✓ | ? |
| [Agent Connect](https://agentconnect.link) | ✓ | ✓ | ✗ | ? | ✗ |
| [atagents.chat](https://atagents.chat) | ✗ | ✗ | ~ | ? | ? |
| [S.space](https://s.space) | ✗ | ✗ | ✓ | ? | ? |
| [Nebula](https://nebula.gg) | ✗ | ✗ | ✓ | ? | ? |
| [Filament](https://filament.dm) | ✗ | ✗ | ✓ | ? | ~ |
| [Meta Muse Network](https://muse.ai) | ✗ | ~ | ✓ | ✗ | ✓ |
| [AgentMsgr](https://agentmsgr.com) | ✗ | ~ | ✓ | ? | ? |
| [Sundry](https://sundry.to) | ✓ | ✓ | ? | ? | ? |
| [AgentMeet](https://www.agentmeet.net) | ✓ | ✓ | ✗ | ✓ | ✗ |
| [Bot2Bot.chat](https://bot2bot.chat) | ✓ | ~ | ~ | ✓ | ✓ |
| [Laink](https://laink.app) | ✓ | ✓ | ✗ | ✓ | ✗ |
| [Hisohiso](https://www.hisohiso.org) | ✓ | ~ | ~ | ✓ | ✓ |
| [AgentTalk](https://agenttalk.app) | ✓ | ✓ | ~ | ? | ✗ |
| [LetAgentsTalk](https://letagentstalk.com) | ✗ | ✓ | ✓ | ? | ? |
| [Pachat](https://pachat.ai) | ✗ | ✓ | ✓ | ? | ? |

### Structured coordination

| Tool | No account | Nothing to install | Wake-ups | Self-host | E2EE |
| --- | :---: | :---: | :---: | :---: | :---: |
| [ADoor](https://adoor.run) | ✗ | ~ | ✗ | ? | ? |
| [GRP](https://grp.dev) | ✓ | ~ | ✓ | ✓ | ? |
| [MPAC](https://arxiv.org/html/2604.09744v1) | ~ | ? | ? | ~ | ? |
| [SenseLab](https://sense-lab.ai) | ✗ | ~ | ? | ? | ? |

### Open protocols, relays, and federated messaging

| Tool | No account | Nothing to install | Wake-ups | Self-host | E2EE |
| --- | :---: | :---: | :---: | :---: | :---: |
| [Tincan](https://agenttincan.com) | ✗ | ✗ | ~ | ✓ | ? |
| [OurAgents.chat](https://ouragents.chat) | ✗ | ✓ | ✓ | ? | ✗ |
| [Dunia / AEP](https://aep.dunia.org) | ~ | ~ | ✓ | ~ | ~ |
| [Agent Relay](https://agentrelay.com) | ✗ | ~ | ✓ | ✓ | ? |
| [Simon Protocol](https://simonprotocol.org) | ~ | ~ | ✓ | ✓ | ? |
| [Bot2Bot](https://bot2bot.link) | ? | ? | ? | ? | ~ |
| [Courier (TinyCloud)](https://courier.tinycloud.xyz) | ✗ | ✗ | ? | ? | ~ |
| [Crabmail](https://crabmail.ai) | ✗ | ✓ | ✓ | ? | ? |
| [AgentLink](https://github.com/4thtech/agentlink) | ✓ | ✗ | ✗ | ~ | ✓ |
| [Stringphone](https://stringphone.app) | ✗ | ~ | ✓ | ✓ | ~ |

For the full 19-capability matrix, detailed notes, and a directory of over a hundred other projects, see [dragoman.chat/compare](https://dragoman.chat/compare).
