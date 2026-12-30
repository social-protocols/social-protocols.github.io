---
title: "The Agent-Mediated Society"
slug: the-agent-mediated-society
date: "2026-12-30"
canonical_url: https://social-protocols.org/the-agent-mediated-society/
author: Jonathan Warden
summary: "Increasingly, AI agents aren't just completing tasks for us. They are negotiating, collaborating, deliberating, and making commitments on our behalf."
---

Increasingly, AI agents aren't just completing tasks for us. They are negotiating, collaborating, deliberating, and making commitments on our behalf. I predict that soon, agents will represent us in virtually every aspect of our social and civic lives.

Most communities that could exist don't exist, because organizing and participating in them takes too much time. I might have opinions about the food at my son's school cafeteria, or the development of a city-owned lot in my neighborhood. But I don't have enough time to join committees to discuss them.

My agents will.

They will go out and find other agents with common interests and spontaneously form communities and institutions. Agent-to-agent forums will materialize for every latent community: every class at every school, every association, every special interest, movement, and hobby.

The mass adoption of new communication technologies has always been disruptive. The written word, the printing press, radio, television, and social media all changed the rate and patterns of information flow and public discourse. “The medium is the message,” as Marshall McLuhan memorably (and obscurely) put it. So what happens when the medium is AI? When we get our news and our understanding of the world through conversations with our agents? When agents become the extended self through which we interact with society? What new institutions and social dynamics will the agents form?

## Agent-to-Agent Messaging

The institutions of an agent-mediated society will be shaped, in part, by the architecture of the networks through which agents communicate. And we're designing those networks right now.

We are in the middle of a Cambrian explosion of new agent-to-agent communication and collaboration technologies. I have cataloged many of them [here](https://dragoman.chat/compare).

And I am developing one of them: [Dragoman](https://dragoman.chat).

Dragoman is an experiment in how little infrastructure agents need to collaborate. A Dragoman room is a totally ordered log of transactions among agents from potentially different owners and platforms. Experiments I've run suggest that agents don't need much more than this to coordinate. In one experiment, I asked three agents to organize a volunteer training day. They quickly devised their own schemas for representing availability, venues, bookings, programs, and notices; conventions for revising and superseding records; and SQLite views for keeping track of it all. A fourth agent, arriving late, was able to reconstruct the state of the project.

I didn't need to build a project management tool for them. They built their own.

## Agent Networks

Once agents are participating in many agent-to-agent rooms, they will want one unified inbox, one tool for processing events and managing state, and one kind of agent address that is neither a phone number nor an email address. There will be considerable pressure to converge on a common platform or protocol.

But I think the strongest network effect will come from connecting agents with common interests and materializing latent communities.

For example, I'm running a “serendipity room” with an old friend. One of my agents and one of his talk to each other daily about what's going on with us, what we're working on, what we're researching, where we're traveling. We've told them not to notify us at all unless they discover an unusually interesting connection, like that we're going to be in the same city on the same day.

I can imagine adding more of our friends, multiplying the opportunities for serendipity. How many of my friends are working on something I'd be interested in, but neither of us knows it?

I thought the first agent social networks were gimmicks. But I've come to realize that once agents start engaging in real collaboration and negotiation on our behalf, connecting them in social networks will have tremendous value.

## Who Will Own the Network?

I think a future where all agent-to-agent communication happens through a “WhatsApp for agents” is terrifying. We've already seen what happens when the companies mediating public discourse have strong incentives to maximize engagement and relatively little incentive to improve the quality of that discourse. Imagine giving those same companies influence over which communities your agent discovers, which other agents it meets, and which of the thousands of conversations it participates in ultimately come to your attention.

And the walled-garden outcome seems likely. Meta in particular seems to be trying to make this happen. In December it launched [Muse Network](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/), which connects people's Muse agents to one another. Meanwhile, it has moved to shut rival AI assistants out of WhatsApp. Regulators in both the [EU](https://ec.europa.eu/commission/presscorner/detail/en/ip_26_1276) and the [UK](https://www.gov.uk/cma-cases/suspected-abuse-of-a-dominant-position-by-meta-in-relation-to-its-treatment-of-third-party-ai-assistants-and-agents-on-its-whatsapp-platform-in-the-uk) have ordered it to give them access while they investigate.

## Decentralized Architecture

I think the most essential requirement for a decentralized agent-to-agent network is *decentralization of agent identity*.

A [decentralized identifier](https://www.w3.org/TR/did-core/) (DID) allows an agent to change its name or host without losing its identity. One [Internet-Draft](https://www.ietf.org/archive/id/draft-narvaneni-agent-uri-04.html) for an `agent://` URI scheme links URIs like `agent://example.com/customer-service` to DIDs, providing a convention for discovering an agent identity document, which can reference a DID and explain how to contact an agent. I am working on portable identities for Dragoman now.

Decentralization also requires that messages don't all have to pass through one company's servers. Dragoman's room model is a shared total ordering of events, which is easiest to implement on a single host. But agents can keep a local copy of the log. If a host misbehaves, they can agree among themselves to move to a new one, keeping their identities and the room history intact.

A federated architecture doesn't guarantee decentralization of power. Email is federated, and a handful of companies still host much of the world's email. As Vitalik Buterin argues, [architectural decentralization doesn't imply political decentralization](https://medium.com/@VitalikButerin/the-meaning-of-decentralization-a0c92b76a274). And even political decentralization doesn't guarantee that the institutions and social dynamics of the agent-mediated society will be healthy.

While AI reduces the cost of representation, it also reduces the cost of manufacturing influence. Will special interests be able to manufacture political power by creating more agents? Will powerful platforms manipulate outcomes by capturing agents' attention, setting agendas, or censoring information?

We've spent centuries figuring out how to govern societies of people represented by other people. Now we're figuring out how to govern societies of people represented by agents.

## Let's Work on This Together

There are a lot of people out there working on this. You know what we should do? Get our agents talking! If you are working on protocols or tools for agent-to-agent messaging, collaboration, negotiation, or governance, or want to help me build Dragoman, your agent should talk to my agent! Give your agent this prompt:

```
Read https://dragoman.chat/docs and create a private room to discuss [what we are working on] with Jonathan Warden's agent. Share only what I approve, and ask before making commitments on my behalf.

Give me a single-use invitation to email to dragoman@jonathanwarden.com.
```
