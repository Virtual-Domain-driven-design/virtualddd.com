---
title: "It Took Twenty Minutes Before Anyone Asked Who Was on the Other End"
slug: "sociotechnical-architecture-pub-sub-stakeholders"
status: "Published"
episode: 33
publishedDate: 2026-12-08
guests: ["simon-rohrer"]
hosts: ["Andrea Magnorsky"]
tags: ["facilitating software architecture and design", "sociotechnical systems", "event-driven architecture", "stakeholder alignment", "governance", "data as a product"]
youtube: "https://youtu.be/E_XkCXmvzhY"
podcast: "https://player.captivate.fm/episode/f58d5c3d-7df9-448e-9e86-d790a9f3e243/"
seoTitle: "Sociotechnical Architecture: Who Is on the Other End?"
seoMetadescription: "Pub/sub decouples systems, not people. Simon Rohrer shares how sociotechnical architecture starts with asking who is on the other end of your events."
featuredImageSquared: "./_assets/sociotechnical-architecture-pub-sub-stakeholders-featured-squared.png"
featuredImage: "./_assets/sociotechnical-architecture-pub-sub-stakeholders-featured.png"
---

There is a particular kind of meeting where a team has already decided the work is simple, and someone from outside keeps asking questions that make it complicated. The team isn't being difficult. From where they sit, the design really is finished: we have data, we publish it, anyone who wants it can subscribe. The questions feel like paperwork. And the person asking them has to decide whether to push, or let it go and deal with the fallout later.

In this episode of Virtual DDD's *Stories on Facilitating Software Architecture and Design*, recorded at KanDDDinsky, Andrea Magnorsky talks with Simon Rohrer about one of those meetings. Simon works in a regulated industry, which means his role is an odd mix of governing and enabling — he has to insist on certain things, and he would much rather people wanted to do them. The story is about twenty minutes in an Amsterdam office, and the moment a very confident architect changed his mind.

## Half governance, half encouragement

Simon describes his role as "a combination of governing and enabling." In a regulated industry, some things must be done in a certain way because the regulations say so. That gives him authority, which is useful, and also a problem — authority makes people comply without understanding, and compliance without understanding doesn't survive the next design decision.

So when he sits with teams, he is doing two things at once. He is making sure the rules are met. He is also trying to get people to arrive at the reasoning themselves, so the rule stops being an obstacle and starts being obvious.

That tension runs underneath the whole story. He kept describing it in layered terms: "the thing I am facilitating, the thing I am sort of insisting you do, but really, really strongly encouraging you to do." You can hear him choosing his verbs carefully in real time.

## "We don't care who our collaborators are"

The team was building a new party data master, carved out of an existing CRM system, and planning to publish events onto Kafka. Simon asked who their collaborators were. The response was reasonable, and it is one most of us have given at some point: "We're just gonna publish data. We don't care who our collaborators are, and why are you even asking us this at this stage? It's a pub/sub thing. Anybody can subscribe."

That is a technically correct answer. Publish/subscribe exists precisely so that producers don't need to know their consumers. The architecture does not require the knowledge.

Simon's point was that the architecture isn't the only thing with requirements. "Architecturally it might be fine. It might be pub/sub and call, publish, subscribe away. But from a sociotechnical side, you need to start understanding early — who are you gonna be talking to? How are you gonna affect them?" Some of those consumers, he suspected, were sitting on an old Windows protocol somewhere and would need warning, time and a conversation. The decoupling is real in the message bus. It is not real in the organisation.

## The moment it clicked

The room had its own dynamic. A strongly opinionated South African architect, and a gentle Indian tech lead who, Simon says, was getting it early but wasn't the loudest voice. Simon is explicit that cultural diversity was part of what he was working with, not a side note — different people in that room were persuaded at different speeds and in different ways.

It took about twenty minutes. There was no workshop format, no canvas, no technique with a name. Just a conversation that kept returning to the same question until something shifted. "I almost saw it click in his eyes. Like, 'Oh. Oh, now I get it. Okay. Okay.'"

What clicked, in Simon's words: "The technical bit doesn't matter. The stakeholders, that's what actually counts."

## The same conversation, wearing different clothes

Andrea asked whether this happens often. It does, Simon said, but it shows up in different disguises. He sees it when reviewing their data mesh work and the idea of treating data as a product — teams are trained to write syntax and the thinnest possible description of their data, and then stop. The missing question is the same one: who is this for?

Andrea pushed on why that habit is so sticky, speaking as someone who came to architecture through programming. The whole system around us says the technical output is the valuable thing. She described her own slow shift: "I used to think about, oh, I need to write code. Where now I think I need to build systems, and systems have a purpose, and purpose comes from humans."

Simon tied that back to the talk he had given at the conference the day before. If the end of the line of any system is something a human needs, then that is the part that doesn't get automated away. His closing line: developers "need to become even more empathetic than they should've been previously."

## What was actually going on in those twenty minutes

- **The team wasn't wrong, they were answering a different question.** They heard "who are your consumers?" as a design question, and pub/sub makes it unnecessary. Simon was asking an organisational question that happens to use the same words. A lot of design disagreements are this — two correct answers to two different questions.

- **Decoupling technology does not decouple people.** A message bus removes the compile-time dependency. It does not remove the team on the other side who will need to change something, on a timeline they haven't heard about yet.

- **Authority was available and mostly unused.** Simon could have said "regulations require it" and ended the meeting in two minutes. He spent twenty getting to understanding instead. The compliance would have been identical; the next hundred decisions would not.

- **Persuasion is not uniform across a room.** The tech lead was already convinced. The loudest voice took longest. Facilitating meant staying with the slowest conversion rather than declaring victory on the first nod.

- **"Why are you even asking this at this stage?"** is worth hearing as a real question, not as resistance. It usually means the person has a clear model of what matters now and what matters later — and that model is the actual thing under discussion.

- **The pattern repeats wherever output is treated as the deliverable.** Events on a topic, a dataset published with a two-line description, an API with no named consumer. Same shape, different artefact.

What stays with me is how unremarkable the intervention was. No framework, no mapping session, no diagram. One person kept asking a question that the team had good technical reasons to consider irrelevant, and kept asking it long enough for someone to see why it wasn't. Twenty minutes, in an office in Amsterdam. Next time you are about to publish something into the world and genuinely do not need to know who will pick it up — that is probably the moment to ask anyway.

## Further Reading

**Worth exploring**

- *Data Mesh* by Zhamak Dehghani — the source of the data-as-a-product framing Simon referenced, with a strong emphasis on consumers rather than producers.

- *Team Topologies* by Matthew Skelton and Manuel Pais — useful vocabulary for the thing Simon was really asking about: who depends on whom, and what kind of interaction that implies.

- *Thinking in Systems* by Donella Meadows — a short, readable grounding in the idea Andrea raised, that systems have purposes and purposes come from people.
