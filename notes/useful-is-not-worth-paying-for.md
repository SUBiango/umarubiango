---
number: 5
title: "A Competition Made Me Think of Doli as a Product"
tag: Lesson
dek: "Useful is not the same as worth paying for."
summary: "V1 worked. Then a competition asked for autonomy and a business. How Doli adds both without breaking its one promise: it never lies."
date: 2026-11-06
excerpt: "Doli V1 has been running on staging for a couple of weeks, and I've been using it myself. It works, and I find it genuinely useful."
tags: [product, ai, strategy]
slug: "useful-is-not-worth-paying-for"
featured_image: "/assets/images/notes/useful-is-not-worth-paying-for.jpg"
featured_image_alt: "The Doli landing page: the headline \"Tell Doli once. It won't let it slip.\" beside a chat showing Doli tracking a contract owed by Ama and offering a draft nudge marked \"Draft, not sent\"."
featured_image_width: 1200
featured_image_height: 630
send: true
broadcast: false
sent: false
---

# A Competition Made Me Think of Doli as a Product

## Two weeks with Doli

Doli V1 has been running on staging for a couple of weeks, and I've been using it myself. It works, and I find it genuinely useful. I tell it things, it remembers them, and the reminders turn up.

That was the goal of V1: prove the core. A task, reminder and notes assistant you talk to in plain language, where the AI reads your message but ordinary code decides what is true.

For me, that was enough. Then a colleague posted a link in our company group chat.

## A link in the group chat

The link was to the Create AI Agents Championship, a global competition run by the Dubai Chamber of Digital Economy. It invites solo creators, teams of up to six and early-stage ventures to build practical, autonomous AI agents. One of its four categories is personal AI assistants.

I started thinking about how I could take part with Doli.

The first problem was obvious. Doli V1 is not autonomous. It doesn't talk to any external tools, and it never says anything in its own words. The challenge was how to add the kind of autonomy people want from a personal assistant without breaking the core promise: Doli never lies.

## Winning means building a product

The second problem took the question further. The competition isn't only about winning. Each category winner gets a grant to develop the agent and the business around it, and has to have a company in Dubai, or set one up, to receive it.

So if I was going to compete, I couldn't treat Doli as just a tool I like. I had to start thinking of it as a product.

That raised a harder question than whether it works: **would anyone pay for it?** Tasks, reminders and notes on their own are hard to charge for. Every phone already has them. A product has to do something people can't easily get elsewhere.

## Who Doli is for now

When I wrote the first spec, I pictured early users mostly in Sierra Leone. Using Doli myself changed that.

The person who needs it most is someone like me: a day job, a side project, and no one to help keep track of either. That's also true of freelancers, solopreneurs and small business owners, where forgetting something costs real money. And it's true of people living between two countries, with family, bills and plans back home in a different time zone.

So Doli is now for **people running more than one thing at once**, wherever they are.

## What I'm adding

For that person, V1 is missing some basics and one big thing. Here's what's being built next:

- **Repeating reminders.** "Remind me every Monday at 9 to send invoices." This was the request I expected V1 to refuse most often.
- **Follow-ups.** "Ama said she'll send the contract by Wednesday." Doli checks in with you the day after if it hasn't come, and you can ask "what am I waiting on?" any time. This is the big one. People running their own thing spend a lot of time chasing other people, and almost no simple tool handles it.
- **Conditions.** "If the proposal isn't done by Friday, flag it."
- **Calendar, read-only.** Your meetings show up in your morning summary, and "remind me to send the notes after the standup" works. If the meeting moves, the reminder moves with it.
- **Drafts.** When a follow-up is overdue, Doli can write a polite nudge for you to send.
- **Voice notes.** Say it on the go instead of typing.
- **Contexts.** Keep work, side projects and home apart: "What's open for the side project?"

This is where Doli starts to act on its own. It notices that a date has passed or a meeting has moved, and does something about it without being asked again.

## More autonomy, same promise

Doli's whole idea is honesty: when it says something happened, it happened. Every new feature is a chance to break that, so each one comes with a rule.

**Only conditions Doli can actually check.** Doli can check its own clock and its own records. It can't see where you are. So if you say "if I get home before 9, remind me to call mum", Doli doesn't pretend:

> I can't tell when you get home, but here's what I can do: tell me "I'm home" before 9:00 PM tonight and I'll remind you to call mum. After 9:00 PM I'll drop it.

You become the sensor. It's less magic than an assistant that claims to know, and much more honest.

**The calendar is read-only.** Doli can read your events to plan around your day. It can't add, move or delete a single one.

**Drafts are the one exception, and they're labelled.** Every reply comes from a template filled in by code. Drafts are the first deliberate exception: the AI writes the nudge to Ama. So a draft is always marked "Draft · not sent", Doli never sends it, and it never says it did. You read it, change it if you like, and send it yourself.

**One tap, not zero.** Later, when Doli can see email, it will be able to notice that Ama replied in the contract thread. That she replied is a fact Doli can check. Whether her reply actually contains the contract is a guess. So Doli will ask, "Ama replied on 'Contract draft'. Mark as received?", and you tap Yes. It's nearly effortless, and it keeps Doli from claiming something it hasn't verified.

The line I keep coming back to:

<p class="emphasis">Doli can draft, suggest and remind, but nothing goes out without your OK.</p>

## Calendar first, email later

I assumed email and calendar would be similar work. They aren't.

Reading someone's Gmail needs what Google calls restricted scopes. An app that stores or passes that data through its own servers has to pass a security assessment by an approved third party, and renew it every year. Google says the review can take several weeks. Calendar access needs normal app verification, which is much lighter.

So the calendar comes first, and email reply detection comes after. That also suits Doli's approach to trust. An inbox is the most private thing anyone could connect, so when Doli asks for it, it should ask for the narrowest access possible, store as little as it can, and say plainly what it reads.

## What's next

The build order is:

1. Repeating reminders
2. Follow-ups and conditions
3. Contexts
4. Voice notes
5. Calendar, read-only

Then a small group of people who fit the "more than one thing" description will use Doli for a few weeks. What they keep using, and what they ask for that Doli can't do yet, will decide what comes after.

The competition is why I started asking these questions. The people using Doli will tell me whether I've answered them.
