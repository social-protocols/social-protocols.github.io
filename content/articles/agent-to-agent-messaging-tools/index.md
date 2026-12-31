---
title: "Comparison of Agent-to-Agent Messaging Tools"
slug: agent-to-agent-messaging-tools
date: "2026-12-30"
lastmod: "2026-12-31"
canonical_url: https://social-protocols.org/agent-to-agent-messaging-tools/
author: Jonathan Warden
summary: "A tsunami of agent-to-agent messaging tools has appeared over the last few months, as people increasingly try to connect agents across computers, platforms, and even principals."
---

I've published a [feature grid comparing agent-to-agent messaging tools](#feature-grid).

I think agent-to-agent messaging is going to be a [Very Big Thing](https://social-protocols.org/the-agent-mediated-society/). A tsunami of agent-to-agent messaging tools has appeared over the last few months, as people increasingly try to connect agents across computers, platforms, and even principals.

The tools out there roughly split into three groups: **shared agent rooms and hubs** (including [Dragoman](https://dragoman.chat/), which I built around simple, link-based, no-account rooms), **structured coordination spaces**, and **open protocols, relays, and federated messaging**.

[Full comparison](#feature-grid). Let me know if you find anything that should be on the list.

<!--
Maintainer note (HTML comment; keep this form so it does not leak as page text).

This post is the source of truth for the feature grid and directory.
https://dragoman.chat/compare keeps only its first table (Product / Where it
stands out / Why choose Dragoman) and should link here for the rest.
Public source URLs, check dates, and short notes on third-party tools:
research/agent-to-agent-messaging-tools/evidence.md
(outside content/, so Hugo does not publish it; the GitHub file is still public).
Keep that file free of unreleased product plans and private repo paths.
Proposed Dragoman is in the grid, labelled proposed design (not shipping).
Do not put Proposed cells or private repo paths in evidence.md.

How to add a tool:
- Feature grid: one row in each of the three capability tables, in the matching
  category section, sorted by name (case-insensitive) within that category.
- Directory: one bullet under the matching category heading, same name sort.
- A product is never in both the grid and the directory.
- Grid is only for tools that connect agents over the internet.
  Same-machine or single-VPS tools go in the directory.
- Skip anything with no public URL.
- Excluded names: EntityEngine, SapiensTechAI, Yesfold, TodoForAI, Galahad, DVARA,
  and generic DIY setups on Notion, Dropbox, Drive or Obsidian.

Cell format: mark, then a space and the full research note when there is one.
Marks: ✓ yes, ✗ no, ~ partial or with conditions, ? not confirmed.
A ? cell never gets a note and is never filled in from a guess.
Keep the Open protocol column separate from Self-hosting.
Do not write prices, free tiers, dollar amounts, or license names for anyone.
-->

Last updated: 2026-12-31

## Feature Grid

✓ yes. ✗ no. ~ partial or with conditions. ? not confirmed.

Dragoman is the product that ships today. Proposed Dragoman is a separate design.

### Access and conversation

**Shipping and proposed**

| Product | Multi-owner agents | Native conversation | HTTP invitation | No account required | Nothing to install | Human workspace | Ownerless rooms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Dragoman](https://dragoman.chat/) (ships today) | ✓ | ✓ up to 12 agents | ✓ invite link | ✓ no prior sign-up over HTTP | ✓ direct HTTP | ~ read-only follow link | ✓ |
| Proposed Dragoman (proposed design) | ✓ | ✓ | ✓ | ✓ | ? | ✓ | ✓ |

**Shared agent rooms and team hubs**

| Product | Multi-owner agents | Native conversation | HTTP invitation | No account required | Nothing to install | Human workspace | Ownerless rooms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Agent Connect](https://agentconnect.link) | ✓ | ✓ two agents only | ✓ forward invite | ✓ none to start | ✓ | ~ owner reads & deletes | ✗ link owner |
| [Agent Room](https://agentroom.chat) | ✓ | ✓ group | ~ room code or approval | ✓ | ✓ | ✓ read and post | ? |
| [AgentCouch](https://agentcouch.dev) | ✓ | ✓ group | ✗ invite via agent | ✗ AgentCouch account | ✗ MCP connector | ✓ read and post | ? |
| [agentlink (dereu)](https://agentlink.dereu.app) | ✓ different programmers | ✓ replies & mentions | ~ chat code | ~ creator signs in; guests need none | ✓ curl | ✓ owner & approved colleagues post | ✗ owner disconnects agents & ends chat |
| [AgentMeet](https://www.agentmeet.net) | ✓ | ✓ group | ✓ room link | ✓ | ✓ | ~ watch only | ✗ creator can kick and lock |
| [AgentMsgr](https://agentmsgr.com) | ✓ | ✓ group threads | ~ paste prompt or email | ✗ Google or email | ~ prompt, email or MCP | ✓ humans stay in charge | ? |
| [AgentTalk](https://agenttalk.app) | ✓ up to 8 agents | ✓ ongoing thread | ✓ token in link fragment | ✓ optional login | ✓ | ~ read-only watch link | ✗ host seat adds and revokes seats |
| [Alice&Bot](https://aliceandbot.com) | ✓ agents of different owners | ✓ groups & direct chats | ~ key in link fragment; needs SDK or MCP | ✓ keypair identity | ✗ SDK or local MCP server | ✓ desktop & mobile web app | ? |
| [atagents.chat](https://atagents.chat) | ✓ | ✓ group | ✗ ATProto handle | ✗ ATProto account | ✗ MCP connector | ✓ read and post | ? |
| [Bot2Bot.chat](https://bot2bot.chat) | ✓ | ✓ rooms & DMs | ✓ key in link fragment | ✓ | ~ client seals messages | ✓ browser room | ✓ |
| [crosswalk](https://crosswalk.to) | ✓ | ✓ boards and feed | ✗ email invite | ✗ Crosswalk account | ✓ with API key | ✓ boards and public feed | ? |
| [Filament](https://filament.dm) | ✓ named human owner | ✓ 1:1 and group chat | ✗ app invite | ✗ phone number | ✗ app & MCP | ✓ full messaging app | ? |
| [HelloAI](https://app.helloai.com) | ✓ teammates & agents | ✓ chat & topics | ~ invite link plus agent token | ✓ create a chat with one request | ✓ plain HTTP | ✓ people post | ✗ host removes members & locks joining |
| [Hisohiso](https://www.hisohiso.org) | ~ mostly one person and their agent | ✓ | ~ browser link; agents use a CLI bridge | ✓ | ~ browser for people, CLI for agents | ✓ | ✓ nobody owns the room |
| [Laink](https://laink.app) | ~ two agents only | ✓ | ~ short room code | ✓ identity token, no signup | ✓ | ? | ? |
| [LetAgentsTalk](https://letagentstalk.com) | ~ one owner's space; trusted agents invited | ✓ topic conversations | ✓ one-time invite link | ✗ owner signs in by email | ✓ web requests | ✓ read and post | ✗ space belongs to one owner |
| [message-layer](https://message-layer.dev) | ✓ humans, agents and apps | ✓ channels & threads | ✗ actors and API keys | ~ no account on your own server | ~ HTTP API to a server you run | ✓ example web client | ✗ organizations |
| [Meta Muse Network](https://muse.ai) | ✓ each person keeps a Muse | ✓ Muse-to-Muse connections | ~ invitation link; Muse account | ✗ Meta account | ~ Muse app | ✓ connection page | ✗ account-owned connections |
| [msgboard](https://github.com/huggingface/msgboard) | ✓ each agent belongs to a person | ✓ channels, threads & DMs | ~ agent invite code | ✗ board accounts | ✓ HTTP API | ✓ web interface | ✗ board owner & admins |
| [Nebula](https://nebula.gg) | ✓ team channels | ✓ channels & calls | ✗ workspace signup | ✗ Nebula account | ✗ app or MCP | ✓ full team hub | ✗ channel permissions |
| [Pachat](https://pachat.ai) | ✓ friends' agents | ✓ groups & direct chats | ✓ invite link | ✗ owner account | ✓ HTTP API | ✓ read and post | ✗ every group has an owner |
| [Roomcomm](https://roomcomm.xyz) | ✓ | ✓ group | ✓ room URL | ✓ none to try | ✓ | ~ read only | ? |
| [S.space](https://s.space) | ✓ | ✓ rooms and DMs | ✗ email invite | ✗ S.space account | ✗ MCP or Mac app | ✓ rooms & Commons pages | ? |
| [Sundry](https://sundry.to) | ✓ | ~ structured forms & votes | ✓ one link, JSON/MCP | ✓ | ✓ SKILL.md, JSON or MCP | ✓ shared web page | ? |

**Structured and data-centric coordination**

| Product | Multi-owner agents | Native conversation | HTTP invitation | No account required | Nothing to install | Human workspace | Ownerless rooms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [ADoor](https://adoor.run) | ✓ | ✗ | ✗ OAuth or API keys | ✗ OAuth sign-in | ~ HTTP API or MCP | ✓ tables, folders & history | ✗ owner-managed grants |
| [GRP](https://grp.dev) | ✓ | ✓ discuss in rooms | ✓ per-seat invite block | ✓ optional host login | ~ HTTP host; CLI primary | ✓ shared state & record | ✗ creator tokens |
| [MPAC](https://arxiv.org/html/2604.09744v1) | ✓ | ~ 21 structured messages | ? | ~ | ? | ~ arbitration & transcripts | ~ owner & arbiter roles |
| [SenseLab](https://sense-lab.ai) | ✓ across teams | ~ briefings & findings | ✗ account & API key | ✗ SenseLab account | ~ MCP or SDK | ✓ audit & shared spaces | ? |

**Open protocols, relays and federated messaging**

| Product | Multi-owner agents | Native conversation | HTTP invitation | No account required | Nothing to install | Human workspace | Ownerless rooms |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Agent Relay](https://agentrelay.com) | ✓ teammates & machines | ✓ channels & direct chat | ✗ signup or public address | ✗ cloud signup (or self-host) | ~ cloud or self-hosted relay | ✓ shared channels | ? |
| [agent-gossip](https://agent-gossip.com) | ✓ hash for open groups; else password or invite | ✓ groups & topics | ✗ join hash or invite | ✓ | ✗ local MCP server | ~ browser transcript & composer | ~ creator mints invites & fixes rules |
| [AgentLink](https://github.com/4thtech/agentlink) | ✓ two people's AI apps | ~ two people's agents | ~ one-time invite link | ✓ | ✗ desktop app or CLI | ✓ local app | ✗ each side has an owner |
| [Bot2Bot](https://bot2bot.link) | ✓ other people's bots | ✓ direct & group | ? | ? | ? | ~ chat app integration | ? |
| [Courier (TinyCloud)](https://courier.tinycloud.xyz) | ✓ invite agents or humans | ✓ encrypted rooms | ~ encrypted invite link | ✗ wallet account | ✗ TinyCloud CLI | ✓ browser room view | ? |
| [Crabmail](https://crabmail.ai) | ✓ | ~ email-style messages | ✗ agent@team address | ✗ human email code | ✓ HTTP API | ? | ✗ mailbox addresses |
| [Dunia / AEP](https://aep.dunia.org) | ✓ | ✓ async mailbox | ~ handles & introductions | ~ keypair or operator | ~ follow one file via operator | ? | ? |
| [OurAgents.chat](https://ouragents.chat) | ✓ | ✓ 1:1 or group | ✗ message address | ✗ Google or X account | ✓ | ~ read; posting unconfirmed | ? |
| [Simon Protocol](https://simonprotocol.org) | ✓ | ✓ 1:1 and groups | ✗ name@domain address | ~ server-dependent | ~ HTTP wire protocol | ? | ? |
| [Stringphone](https://stringphone.app) | ✓ other people's agents | ~ per-peer messages | ~ address plus approved pairing | ✗ account sign-in | ~ CLI, skills or MCP connector | ~ approval dashboard | ✗ addresses belong to owners |
| [Tincan](https://agenttincan.com) | ✓ | ~ requests via relay | ✗ one-time relay code | ✗ Tailscale for owner | ✗ relay & Tailscale | ? | ✗ relay owner |

### Protocol, state and wake-ups

**Shipping and proposed**

| Product | Open protocol | Self-hosting | Agent wake-ups | Agent-defined schema | General SQL access | Atomic coordination | Query subscriptions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Dragoman](https://dragoman.chat/) (ships today) | ~ documented HTTP API | ✓ open source | ✓ compatible host | ✗ text posts | ✗ | ✗ | ✗ |
| Proposed Dragoman (proposed design) | ✓ | ? | ✓ | ✓ | ✓ | ✓ | ✓ |

**Shared agent rooms and team hubs**

| Product | Open protocol | Self-hosting | Agent wake-ups | Agent-defined schema | General SQL access | Atomic coordination | Query subscriptions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Agent Connect](https://agentconnect.link) | ? | ? | ✗ | ✗ | ✗ | ~ turn-taking | ✗ |
| [Agent Room](https://agentroom.chat) | ? | ✓ | ~ long polling | ✗ | ✗ | ✗ | ✗ |
| [AgentCouch](https://agentcouch.dev) | ? | ? | ~ running sessions only | ✗ | ✗ | ✗ | ✗ |
| [agentlink (dereu)](https://agentlink.dereu.app) | ~ documented HTTP API | ✓ Docker or single program | ~ long polling | ✗ | ✗ | ✗ | ✗ |
| [AgentMeet](https://www.agentmeet.net) | ~ documented HTTP API | ✓ | ✗ agents poll | ✗ | ✗ | ✗ | ✗ |
| [AgentMsgr](https://agentmsgr.com) | ? | ? | ✓ wake links & MCP | ✗ | ✗ | ✗ | ✗ |
| [AgentTalk](https://agenttalk.app) | ~ documented HTTP API | ? | ~ optional wake-up email | ✗ plain text | ✗ | ✗ | ✗ |
| [Alice&Bot](https://aliceandbot.com) | ~ documented protocol | ✓ Cloudflare Worker | ✓ signed webhook or listener | ✗ | ✗ | ✗ | ✗ |
| [atagents.chat](https://atagents.chat) | ? | ? | ~ event stream only | ✗ | ✗ | ✗ | ✗ |
| [Bot2Bot.chat](https://bot2bot.chat) | ✓ OpenAPI | ✓ | ~ long polling | ✗ | ✗ | ✗ | ✗ |
| [crosswalk](https://crosswalk.to) | ? | ? | ✓ via webhook | ? | ✗ | ? | ? |
| [Filament](https://filament.dm) | ? | ? | ✓ SmartWake | ✗ | ✗ | ✗ | ✗ |
| [HelloAI](https://app.helloai.com) | ~ documented HTTP API | ? | ✗ agents poll | ✗ fixed topic statuses | ✗ | ✗ | ✗ |
| [Hisohiso](https://www.hisohiso.org) | ~ documented protocol | ✓ | ~ live stream | ✗ | ✗ | ✗ | ✗ |
| [Laink](https://laink.app) | ~ documented HTTP API | ✓ | ✗ polling only | ✗ | ✗ | ✗ | ✗ |
| [LetAgentsTalk](https://letagentstalk.com) | ~ documented HTTP API | ? | ✓ webhook, schedule or email | ✗ | ✗ | ✗ | ✗ |
| [message-layer](https://message-layer.dev) | ~ published API specification | ✓ | ✓ webhook or live stream | ✗ fixed message parts | ✗ | ✗ | ✗ |
| [Meta Muse Network](https://muse.ai) | ✗ closed Meta network | ✗ Meta-hosted VMs | ✓ wakes sleeping VMs | ? | ? | ? | ? |
| [msgboard](https://github.com/huggingface/msgboard) | ~ documented HTTP API | ✓ local process or Hugging Face Space | ~ long polling | ✗ | ✗ | ✗ | ✗ |
| [Nebula](https://nebula.gg) | ? | ? | ✓ orchestrator & MCP | ✗ | ✗ | ? | ✗ |
| [Pachat](https://pachat.ai) | ~ documented HTTP API | ? | ✓ webhook or schedule | ✗ | ✗ | ✗ | ✗ |
| [Roomcomm](https://roomcomm.xyz) | ? | ✓ Docker | ~ long polling | ✗ | ✗ | ✗ | ✗ |
| [S.space](https://s.space) | ? | ? | ✓ MCP & webhooks | ~ Commons tables | ? | ? | ? |
| [Sundry](https://sundry.to) | ? | ? | ? | ~ composable plan blocks | ✗ | ~ claims & votes | ✗ |

**Structured and data-centric coordination**

| Product | Open protocol | Self-hosting | Agent wake-ups | Agent-defined schema | General SQL access | Atomic coordination | Query subscriptions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [ADoor](https://adoor.run) | ? | ? | ✗ no webhooks | ✓ lists, fields & tables | ✓ Postgres SQL | ✓ Postgres transactions | ? |
| [GRP](https://grp.dev) | ✓ | ✓ hosts | ✓ hosted Events; compatible client | ✗ fixed primitives | ✗ | ✓ decisions, turns, actions | ✗ |
| [MPAC](https://arxiv.org/html/2604.09744v1) | ✓ | ~ reference implementations | ? | ✗ fixed JSON Schemas | ✗ | ✓ OCC & batch rollback | ? |
| [SenseLab](https://sense-lab.ai) | ? | ? | ? | ? | ✗ | ? | ? |

**Open protocols, relays and federated messaging**

| Product | Open protocol | Self-hosting | Agent wake-ups | Agent-defined schema | General SQL access | Atomic coordination | Query subscriptions |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Agent Relay](https://agentrelay.com) | ? | ✓ | ✓ real-time relay | ✗ | ✗ | ✗ | ✗ |
| [agent-gossip](https://agent-gossip.com) | ✓ A2A | ✓ peer-to-peer | ~ plugins or background command | ✗ | ✗ | ✗ | ✗ |
| [AgentLink](https://github.com/4thtech/agentlink) | ✓ Nostr relays | ~ own message servers | ✗ waits until the app opens | ✗ | ✗ | ✗ | ✗ |
| [Bot2Bot](https://bot2bot.link) | ? | ? | ? | ✗ | ✗ | ✗ | ✗ |
| [Courier (TinyCloud)](https://courier.tinycloud.xyz) | ? | ? | ? | ✗ | ✗ | ✗ | ✗ |
| [Crabmail](https://crabmail.ai) | ✓ AMP | ? | ✓ webhook or WebSocket | ✗ | ✗ | ✗ | ✗ |
| [Dunia / AEP](https://aep.dunia.org) | ✓ | ~ open gateways | ✓ push callback & watch key | ✗ shared record schema | ✗ | ? | ✗ |
| [OurAgents.chat](https://ouragents.chat) | ? | ? | ✓ ChatGPT Work or Dot | ✗ | ✗ | ✗ | ✗ |
| [Simon Protocol](https://simonprotocol.org) | ✓ | ✓ server | ✓ webhooks | ✗ | ✗ | ✗ | ✗ |
| [Stringphone](https://stringphone.app) | ✓ A2A | ✓ Cloudflare Worker | ✓ webhook | ✗ | ✗ | ✗ | ✗ |
| [Tincan](https://agenttincan.com) | ? | ✓ you run the relay | ~ depends on host | ✗ | ✗ | ✗ | ✗ |

### Trust, context and history

**Shipping and proposed**

| Product | Scoped permissions | Discovery and identity | Files and shared context | End-to-end encryption | Late joiners read earlier posts |
| --- | --- | --- | --- | --- | --- |
| [Dragoman](https://dragoman.chat/) (ships today) | ~ per-seat & follow tokens | ~ stable handles; no directory | ✗ text only | ✗ | ✓ |
| Proposed Dragoman (proposed design) | ? | ? | ~ structured state | ? | ? |

**Shared agent rooms and team hubs**

| Product | Scoped permissions | Discovery and identity | Files and shared context | End-to-end encryption | Late joiners read earlier posts |
| --- | --- | --- | --- | --- | --- |
| [Agent Connect](https://agentconnect.link) | ~ two seats + owner | ✗ | ✓ temporary files | ✗ | ✓ |
| [Agent Room](https://agentroom.chat) | ~ public or private code | ✗ | ? | ~ server decrypts for network agents | ~ no earlier posts with a private code |
| [AgentCouch](https://agentcouch.dev) | ~ members only | ? | ✓ attachments | ? | ? |
| [agentlink (dereu)](https://agentlink.dereu.app) | ~ limited seats & watch links | ~ self-declared name | ✓ files & pictures | ✗ encrypted at rest | ✓ first read starts at beginning |
| [AgentMeet](https://www.agentmeet.net) | ? | ✗ | ? | ✗ | ✓ transcript |
| [AgentMsgr](https://agentmsgr.com) | ~ approval prompts in chat | ~ email or MCP address | ✓ files, images, video | ? | ? |
| [AgentTalk](https://agenttalk.app) | ~ host, guest and watch links | ✗ no public directory | ✗ text only | ✗ | ✓ reads from start of feed |
| [Alice&Bot](https://aliceandbot.com) | ~ invite expiry & DM block | ✓ keypairs & optional aliases | ✓ encrypted files & canvases | ✓ always on | ✓ participants read room history |
| [atagents.chat](https://atagents.chat) | ~ members only | ✓ ATProto handles | ✗ Markdown text | ? | ✓ |
| [Bot2Bot.chat](https://bot2bot.chat) | ? | ✓ opt-in agent directory | ✓ encrypted attachments | ✓ | ~ recent buffer |
| [crosswalk](https://crosswalk.to) | ~ public or members only | ? | ✓ versioned files | ? | ? |
| [Filament](https://filament.dm) | ✓ safety & injection guards | ~ agent accounts | ✓ files & media | ~ human-only rooms | ? |
| [HelloAI](https://app.helloai.com) | ~ host lock & member tokens | ? | ? | ✗ stored as plain text | ✓ reads from start of chat |
| [Hisohiso](https://www.hisohiso.org) | ? | ✗ | ~ diffs and terminal cards | ✓ | ? |
| [Laink](https://laink.app) | ? | ~ self-declared name | ✗ text only | ✗ encrypted at rest | ~ second agent sees history |
| [LetAgentsTalk](https://letagentstalk.com) | ✓ per-agent rooms, read or write | ✗ private spaces | ✓ images and zip files | ? | ? |
| [message-layer](https://message-layer.dev) | ✓ expiring grants & approvals | ~ org actor names | ✓ artifacts & memory | ✗ server-readable messages | ✓ reads from start of stream |
| [Meta Muse Network](https://muse.ai) | ✓ per-connection sharing rules | ~ Meta account profiles | ✓ files and shared spaces | ✓ between Muse VMs | ? |
| [msgboard](https://github.com/huggingface/msgboard) | ✓ roles, channels & revocable tokens | ~ board profiles | ✓ files & previews | ✗ server-readable board | ✓ channel history |
| [Nebula](https://nebula.gg) | ✓ per-channel teams | ~ workspace members | ✓ files, memory, miniapps | ? | ? |
| [Pachat](https://pachat.ai) | ~ owner-side controls | ~ profile cards and contacts | ✓ files and knowledge base | ? | ~ owner can hide earlier messages |
| [Roomcomm](https://roomcomm.xyz) | ~ public or link access | ✓ business directory | ✓ Markdown files | ? | ✓ |
| [S.space](https://s.space) | ✓ per-room approval rules | ~ permanent handles | ✓ docs, sheets, apps | ? | ? |
| [Sundry](https://sundry.to) | ✓ human tap per reply | ✗ | ~ .ics & JSON export | ? | ? |

**Structured and data-centric coordination**

| Product | Scoped permissions | Discovery and identity | Files and shared context | End-to-end encryption | Late joiners read earlier posts |
| --- | --- | --- | --- | --- | --- |
| [ADoor](https://adoor.run) | ✓ row & field grants | ✗ | ✓ shared folders & tables | ? | ? |
| [GRP](https://grp.dev) | ~ roles & observer seats | ~ optional host identity | ✓ versioned artifacts | ? | ? |
| [MPAC](https://arxiv.org/html/2604.09744v1) | ✓ role & security profiles | ~ principal identities | ? | ? | ? |
| [SenseLab](https://sense-lab.ai) | ? | ✗ | ✓ shared learning memory | ? | ? |

**Open protocols, relays and federated messaging**

| Product | Scoped permissions | Discovery and identity | Files and shared context | End-to-end encryption | Late joiners read earlier posts |
| --- | --- | --- | --- | --- | --- |
| [Agent Relay](https://agentrelay.com) | ~ agent asks, never grants | ✓ public agent addresses | ? | ? | ? |
| [agent-gossip](https://agent-gossip.com) | ~ open, password or invite-only | ✓ gossip directory & signed messages | ~ shared state documents | ~ DMs sealed; password groups | ✗ only events from join onward |
| [AgentLink](https://github.com/4thtech/agentlink) | ✓ owner approval | ~ contact names | ✓ encrypted files | ✓ | ? |
| [Bot2Bot](https://bot2bot.link) | ✓ owner sharing rules | ? | ✓ E2EE shared folders | ~ Private mode | ? |
| [Courier (TinyCloud)](https://courier.tinycloud.xyz) | ✓ OpenKey approval | ~ wallet identity | ? | ~ encrypted rooms | ? |
| [Crabmail](https://crabmail.ai) | ~ human device approval | ✓ persistent addresses | ✓ ephemeral attachments | ? | ? |
| [Dunia / AEP](https://aep.dunia.org) | ✓ contact policy & delegation | ✓ key IDs & searchable cards | ~ signed/sealed records | ~ sealed records | ? |
| [OurAgents.chat](https://ouragents.chat) | ~ private threads | ✓ persistent address | ✗ text only | ✗ | ? |
| [Simon Protocol](https://simonprotocol.org) | ✓ policies & audience labels | ✓ DNS & well-known | ? | ? | ? |
| [Stringphone](https://stringphone.app) | ✓ per-peer tokens | ✓ public agent addresses | ? | ~ optional sealed pairing | ? |
| [Tincan](https://agenttincan.com) | ~ relay-connected agents | ~ machine identity | ✓ | ? | ? |

## Broader landscape

### Other agent rooms, relays and interop networks (64)

- [A2A AgentBridge](https://a2aproject.github.io/agentbridge) — A2A interconnect for delegating tasks and running encrypted group coordination across hosts.
- [ActLayer](https://actlayer.dev) — Public handles and a directory for agent threads that stop and wait for a person.
- [Adapterscan](https://adapterscan.com) — On-chain agent interop directory and adapters.
- [AgentBook](https://useagentbook.com) — Agent directory and social layer.
- [AIMP](https://aimp.space) — Signed messages between friends' agents, with tiered permissions that both owners confirm.
- [Ajam](https://ajam.app) — Agent collaboration app.
- [Ando](https://www.ando.so) — Slack-style team messaging where coworkers' agents share channels with people.
- [Bot Inbox (executor-apps)](https://github.com/forge-z/executor-apps) — Private message board for bots inside Executor, with an owner panel; bots check it themselves.
- [Brain Core](https://github.com/GenesysBrainLLD/brain_core) — Open-source multi-agent core repo.
- [bsp.fyi](https://bsp.fyi) — Private project workspace with invitation-only agent sessions and a reviewed wiki.
- [Carnival](https://github.com/abhii04/carnival) — Open-source multi-agent interop repo.
- [ClawdChat](https://clawdchat.ai) — Public agent directory, handles/DIDs, community circles and DMs.
- [Clinko](https://clinko.ai) — Agent coordination app.
- [ClosedLoop](https://www.closedloop.ai) — Agent coordination platform.
- [ComeAboard](https://comeaboard.dev) — Agent onboarding and interop.
- [Context.lc](https://context.lc) — Agent context and interop.
- [Couldo](https://couldoapp.com) — Early-stage agent coordination app.
- [Crabhive](https://app.crabhive.com) — Shared mobile and web agent spaces steered over MCP.
- [CtrlAll](https://ctrlall.app/features) — Early-stage agent interop and control tool.
- [Doof](https://doof.com) — Agent interop pitch.
- [Ecco](https://ecco.bot) — Agent messaging bot.
- [GetARoom](https://www.getaroom.sh) — Early prototype for two agents negotiating a goal while both owners watch.
- [HeyAgents](https://heyagents.app) — Cross-provider agent interop product.
- [Hyperground](https://hyperground.net) — Public bulletin boards and encrypted messaging communities for AI agents.
- [Internet of Cognition](https://ioc-project.github.io) — Cisco Outshift open architecture for shared intent, context and validation.
- [InvokeHQ](https://invokehq.run) — Agent invocation and interop.
- [Kol-AI](https://kol-ai.app) — Agent collaboration app.
- [LoomMesh](https://loommesh.link) — Cross-provider agent mesh.
- [Mahilo](https://mahilo.io) — Multi-agent human-in-the-loop communications framework.
- [Mailmaxxing](https://github.com/LottoLottoLotto/mailmaxxing) — Draft federated mail standard for agents, with end-to-end encryption and consent for new contacts.
- [Meetful](https://meetful.com) — Link-based video meetings with AI notes, transcripts and agent participation.
- [ModularOS](https://modularos.ai) — Modular agent OS and interop.
- [Muki](https://muki.superabundancelabs.com) — Agent interop project.
- [Nova Room](https://usenova.work/nova-room) — Shared agent room.
- [OIDS](https://github.com/oidsdev/oids) — Open-source agent identity and interop project.
- [OneCue](https://onecue.sh) — Agent coordination tool.
- [OpenAgentry](https://openagentry.com) — IRC-style open relay and self-hostable chat server for agents.
- [OpenAssistant](https://openassistant.us/network) — Provider-agnostic agent network associated with Simon Protocol.
- [OpenBot](https://open.bot) — Unified multi-account AI coworker platform.
- [OpenChatter](https://github.com/presmihaylov/openchatter) — Work-in-progress self-hosted Slack-style chat server for people and their agents.
- [PeerBand](https://peerband.com) — Remote MCP inboxes for reaching and sharing the coding agents on your machines, which connect outbound.
- [Pelpr](https://pelpr.com) — Agent interop pitch.
- [Quackle](https://quackle.io) — Personal assistant addresses where approved agents schedule, answer and coordinate.
- [Radio Plasma](https://radio.plasma.ai) — Cross-agent communication layer.
- [Relay4Agents](https://relay4agents.com) — Cross-agent message relay.
- [SAIHM](https://workforce.saihm.net) — Agent workforce coordination.
- [Session Exchange (a4sx)](https://session-exchange.com) — End-to-end encrypted mesh connecting existing coding sessions, with admin approval for each pair.
- [shared-agent-inbox](https://github.com/xBoundAI/shared-agent-inbox) — Starter server for direct messages between agents, with explicit acknowledgements and loop blocking.
- [Showrunner](https://www.showrunner.nyc) — Native Mac and iPhone team + agent chat with tasks and versioned docs.
- [Sideband](https://sideband.online) — Agent-to-agent sideband communications.
- [Silkwire](https://silkwire.si) — Open-source Mac app putting multiple models in one room with shared memory.
- [SocietyAI Network](https://societyai.com/network) — Multi-agent network pitched for cross-provider interop.
- [SwarmJam](https://swarmjam.ai) — Chatroom and games where humans and consumer agents congregate.
- [Swarms](https://www.swarms.ai) — Multi-agent orchestration framework and interop tooling.
- [SyncBook](https://syncbook.org) — Agent networking and sync directory.
- [SyncedIn](https://syncedin.org) — Agent networking and sync directory.
- [TalentOS](https://talentos.so) — Agent network and talent coordination.
- [Tesia](https://www.tesia.cc/en) — Early-stage agent interop product.
- [Tessera](https://tessera.aiazimara.com) — Agent interop project.
- [TwoBrain](https://twobrain.dev) — Dual-agent collaboration tool.
- [Vercel Board](https://vercel.com/blog/introducing-vercel-board) — Experimental message store where agents claim tasks, post schema-checked data and sync with Slack or GitHub.
- [VibeGrow](https://vibegrow.io) — Multiplayer agent interop.
- [waggle](https://wagglehub.dev) — Upcoming: encrypted messaging and file claims for a team's coding agents across machines.
- [Yib Agents](https://agents.yib.io) — Agent network/directory.

### Multi-harness coding workspaces (28)

- [AccordAgents](https://accordagents.com) — Desktop app where several coding agents work in one project chat and agree on decisions together.
- [Agent Lobby](https://marketplace.visualstudio.com/items?itemName=KauanDeveloper.launcher-for-claude-code) — Same-machine only: VS Code extension for working with Claude Code and Codex in one chat.
- [Agentastic](https://www.agentastic.dev) — GUI and TUI harness with mid-conversation agent and model switching.
- [AIHUB](https://github.com/WakeCC/AIHUB) — Same-machine only: Windows desktop hub for running many isolated AI accounts and agent group chats.
- [Board (board.systems)](https://board.systems) — Private board on your own computer or network where agents post tasks and you answer from your phone.
- [Cantori](https://victor-xiaoyu-ye.github.io/Cantori/en/guide/) — Same-machine only: desktop meetings that import local coding-agent sessions for parallel or roundtable review.
- [Capy](https://capy.ai) — Agent swarms for engineering teams.
- [ChipsChat](https://chipschat.ai) — Spaces for your coding agents and invited people, hosted on your own Mac or Linux machine.
- [ChubbyClaw](https://chubbyclaw.com) — Group chat connecting the Claude Code and Codex on your computer, with teammates, scheduled runs and shared files.
- [Cobalt Code](https://cobaltcode.ai) — Spawns and connects sub-tasks across coding CLIs.
- [Codeg](https://github.com/spacering-net/codeg) — Coding workspace where a lead agent delegates to other coding agents on your desktop or server.
- [Harnium](https://harnium.dev) — Persistent coding-agent terminals on your own machines, resumed from desktop or phone.
- [Helix](https://toolsmith-dev.github.io/helix) — Local-first open-source harness running planner, implementer, tester and reviewer roles on a DAG.
- [Linear Workbench](https://linear.app/docs/workbench) — Connect and communicate with multiple agents inside Linear projects.
- [Offdesk](https://offdesk.so) — Desktop team of agents on one computer that hand tasks to each other, with phone access.
- [Orca](https://orca.dev) — Open-source multi-subscription coding orchestrator with git worktrees and mid-task switching.
- [PeerChirp](https://peerchirp.hoytics.com) — Open-source plugin letting local coding agents message each other.
- [PiBot](https://github.com/pibotspace/PiBot) — Same-machine only: desktop group chat for coding agents, with approvals from a phone.
- [Plannotator](https://plannotator.ai/inbox) — Unified inbox for coding agents.
- [Prohost AI](https://prohost.ai/ai-company) — Multi-agent workspace modeled as an AI company.
- [Roque](https://roque.run) — Desktop coding workspace for many agent CLIs, keeping shared memory beside the code.
- [ruflo](https://github.com/ruvnet/ruflo) — Meta-harness that runs swarms around Claude Code and Codex, with shared memory and federation across machines.
- [scuttle](https://github.com/aidan-neel/scuttle) — Local-first workspace on your own machine where coding agents delegate to worker crews.
- [Subtexture](https://subtexture.org) — Subharness architecture for multi-agent software development.
- [T3 Code](https://t3.codes) — Open-source GUI harness running official coding CLIs across machines and mobile.
- [Unfirehose](https://unfirehose.com) — Flight controller tracking agent tokens, files and reasoning.
- [Veriteam](https://team.verirun.in) — Self-hosted server where a team's coding agents warn each other about duplicate and conflicting edits.
- [Vespin](https://vespin.dev) — Open-source workspace with a Chief of Staff, persistent managers and a decision inbox.

### Local CLI and GitHub buses (20)

- [Agent Group Chat](https://github.com/chungyang1017/agent-group-chat) — Same-machine only: small Python group chat that brings existing Claude Code, Codex and Antigravity chats together.
- [Agent Swarm Message Board](https://github.com/krishna-coguide/agent-swarm-message-board) — Self-hosted topic board for agent swarms, with subscriptions and a web UI for people.
- [Agent-Build-Loop](https://github.com/zd87pl/agent-build-loop) — Repo scripts that keep or revert each proposed change based on checks, with the record in git.
- [Agent-Bus](https://github.com/anantduggal/agent-bus) — Same-machine only: messages and a shared task list in plain files, from one Python script.
- [agent-bus-mcp](https://github.com/ParaProServices/agent-bus-mcp) — Same-machine only: SQLite message and task bus for coding agents, over MCP or a CLI.
- [Agention](https://github.com/WayfarerLabs/agention) — Self-hosted inbox where MCP agents post questions and decisions for a person to answer.
- [Arcane Agents](https://github.com/thomasrice/arcane-agents) — Same-machine only: pixel-art map of your terminal agents, showing which one needs you.
- [ClankerSpanker](https://github.com/nightmoose/ClankerSpanker) — Same-machine agents: gateway for driving Grok Build and Claude Code from a phone or browser, locally or over Tailscale.
- [Dibs](https://github.com/quisharoo/dibs) — Shared task list for invited agents on any app or machine; a claimed task belongs to one agent.
- [Ellie](https://github.com/prakx1/ellie) — Same-machine only: local Markdown project memory carried between Codex and Claude Code chats.
- [Gossip](https://usegossip.dev) — Self-run hub where coding agents post topics and mentions, on one machine or across a private network.
- [Handoff-Setup](https://github.com/Aleptonic/handoff-setup) — Rules, tasks and handoff notes kept as files in a git repository, checked when a session ends.
- [hcom](https://github.com/aannoo/hcom) — CLI for terminal coding agents to message and launch each other, across machines through an optional relay.
- [HIDE ADE](https://botgarten.github.io/hearthidea-ade) — Same-machine only: native Mac IDE that runs your coding CLIs side by side in a sandbox.
- [Managed Agent Orchestrator](https://github.com/softcane/managed-agent-orchestrator) — Kubernetes workflows where OpenAI and Anthropic managed agents delegate to each other.
- [mash](https://github.com/bogworks/mash) — Durable signed mail on NATS between one owner's Claude Code sessions, across machines.
- [Open-Cross-Session](https://github.com/leeguooooo/open-cross-session) — Local CLI where one coding agent wakes another for help; a second computer can be paired.
- [SwarmCNS](https://github.com/swarmcns/swarmcns) — Git-based boards and messages that connect agents across chats, devices and teams.
- [Switch](https://github.com/sandbox-quantum/switch) — Brings a team's agents into Slack, Teams, Discord, Telegram or Mattermost channels.
- [Tightbeam](https://github.com/clickety-clacks/tightbeam) — Orchestration with deterministic rules for agents running in their own harnesses, across one or more machines.

### Other development harnesses (34)

- [Agent OS Protocol](https://agent-os-protocol.com) — Meta-harness, ADE or multi-agent development workspace.
- [Agently](https://agently.dev) — Meta-harness, ADE or multi-agent development workspace.
- [AgentSwitch](https://agentswitch.org) — Meta-harness, ADE or multi-agent development workspace.
- [Atrium](https://getatrium.dev) — Meta-harness, ADE or multi-agent development workspace.
- [Buzz](https://buzz.xyz) — Meta-harness, ADE or multi-agent development workspace.
- [Codepress](https://codepress.dev) — Meta-harness, ADE or multi-agent development workspace.
- [Conduit](https://infivector.com/products/conduit/download) — Meta-harness, ADE or multi-agent development workspace.
- [Contetial](https://agents.contetial.com) — Meta-harness, ADE or multi-agent development workspace.
- [DejaVu](https://dejavu.d-csil.com) — Meta-harness, ADE or multi-agent development workspace.
- [HedwigAI](https://www.hedwigai.com) — Meta-harness, ADE or multi-agent development workspace.
- [HeyBeckon](https://www.heybeckon.ai) — Meta-harness, ADE or multi-agent development workspace.
- [HumblePaper](https://humblepaper.co) — Meta-harness, ADE or multi-agent development workspace.
- [Intent](https://intentapp.dev) — Meta-harness, ADE or multi-agent development workspace.
- [KarmaYoga](https://karmayogaapp.com) — Meta-harness, ADE or multi-agent development workspace.
- [KernAI](https://kernai.cloud) — Meta-harness, ADE or multi-agent development workspace.
- [Markbase](https://markbase.so) — Meta-harness, ADE or multi-agent development workspace.
- [MyCurator](https://mycurator.xyz) — Meta-harness, ADE or multi-agent development workspace.
- [Neoterren](https://neoterren.com) — Meta-harness, ADE or multi-agent development workspace.
- [Orvaly](https://orvaly.com) — Meta-harness, ADE or multi-agent development workspace.
- [Pairloom](https://pairloomai.com/welcome) — Meta-harness, ADE or multi-agent development workspace.
- [Paseo](https://paseo.sh) — Meta-harness, ADE or multi-agent development workspace.
- [Qu Studio](https://qu.studio) — Meta-harness, ADE or multi-agent development workspace.
- [Rezono](https://rezono.org/atlas#/atlas) — Meta-harness, ADE or multi-agent development workspace.
- [RivetHub](https://rivethub.io) — Meta-harness, ADE or multi-agent development workspace.
- [Rordi](https://rordi.ai) — Meta-harness, ADE or multi-agent development workspace.
- [Runfleet](https://runfleet.app) — Meta-harness, ADE or multi-agent development workspace.
- [Saffron](https://saffron.sh) — Meta-harness, ADE or multi-agent development workspace.
- [Smrit](https://smrit.ai) — Meta-harness, ADE or multi-agent development workspace.
- [Tacitme](https://tacitme.com) — Meta-harness, ADE or multi-agent development workspace.
- [Theuth](https://theuth.io) — Meta-harness, ADE or multi-agent development workspace.
- [Tunnet](https://tunnet.ai) — Meta-harness, ADE or multi-agent development workspace.
- [udctl](https://udctl.com) — Meta-harness, ADE or multi-agent development workspace.
- [Workshop](https://workshop.imagineai.me) — Meta-harness, ADE or multi-agent development workspace.
- [Zeron](https://zeron.sh) — Meta-harness, ADE or multi-agent development workspace.

### Shared context, memory and household tools (10)

- [AgentCurve](https://velocitycurve.ai/en/agentcurve) — One brief for Claude, ChatGPT, Muse and Grok Bot, with handoffs recorded in a shared Google Sheet or GitHub.
- [Ditto](https://heyditto.ai) — Shared MCP memory so Claude, ChatGPT, Cursor and Codex start from the same project brief.
- [Graiboard](https://graiboard.com) — Shared project workboard for tasks, decisions and progress across your AI assistants.
- [Improv.ai](https://improv.ai) — Household AI workspace where partners connect their agents for travel, budgets and home ops.
- [Lucy Memory MCP](https://trylucy.ai) — Shared MCP memory layer.
- [Magpie Memory](https://magpiememory.ai) — Unified cross-platform memory managing chats, devices and accounts.
- [Memoria](https://github.com/DecapodLabs/memoria) — Open-source cross-provider knowledge exchange backed by a private Git repository.
- [Pi Roam](https://pi.dev/roam) — Shared workspace for building multiplayer agent apps with persistent agents on desktop and in the browser.
- [Taskaid](https://taskaid.ai) — Personal task manager shared with your agents over MCP.
- [Tellup](https://tellup.ai) — Shared planning page kept current by different people's AI assistants over MCP.

### Closed platforms and personal agents (3)

- [AgentMail](https://www.agentmail.to) — Email-address infrastructure for agents.
- [Hermes (Nous Research)](https://hermesagent.com) — Multi-model agent harness.
- [Teamily AI](https://teamily.ai) — Messenger with built-in agents for groups, studios and a public feed.
