---
title: "OneMira C1: a recorder that keeps your words on your phone, if you let it"
date: 2026-12-29T18:00:00.000Z
updated: 2027-01-02
author: eric
description: "First impressions of the OneMira C1 voice recorder: the hardware, German live transcription, where your recordings go according to the app's code, and why you should ask before recording in Germany."
categories: [blog]
tags: [onemira, voice-recorder, privacy, android, transcription]
---
*Disclosure: I got the C1 for free. These are my first impressions, not a long-term test.*

[![Where your words go: recordings, transcripts and notes stay on the phone unless you add your own key](/assets/uploads/onemira-where-your-words-go.png)](/assets/uploads/onemira-where-your-words-go.png)

The OneMira C1 is a small voice recorder with one job: press the button, talk, get text. Your phone could do that too, with a local app. But the C1 only needs one press, with no unlocking and no looking for an app, and that probably makes it the quicker one to reach for.

What interested me more is the question behind every gadget like this: where do my words go?

## The device

It looks sleek. The button is aluminium; the sides look and feel like plastic to me. OneMira's [product page](https://onemira.com/products/c1) says sandblasted aluminium, while the machine-readable data behind the same page says anodised aluminium alloy and plastic, without saying which part is which. The disc on top turns slowly while it records, which is a lovely detail and also tells you at a glance that it is running.

The button is my main complaint. It is a little hard to press, and you don't feel much of a click.

For the price, the quality is good. On 29 December 2026, OneMira's [German shop page](https://onemira.com/de/products/c1) had a holiday offer until 31 December: €78.95 instead of €121.95 with 32 GB, and €96.95 instead of €140.95 with 64 GB. A [review from December](https://www.alucare.fr/en/avis-onemira-c1/) lists the same prices.

**Battery:** in half an hour it lost about 4%, and I wasn't even recording the whole time. OneMira [claims up to 45 hours](https://onemira.com/products/c1). OneMira says live use over Bluetooth needs more battery than recording alone, and that the 45 hours are for recording alone. One short reading proves nothing, so I'll watch how it does over a few days.

## The app

The app is tidy and close to what I would want: transcription on the phone by default, cloud services only if you add them. On top of that come notes and a wiki that grows out of your recordings.

Most of these extras need an AI provider. You can pick one of the big ones with your own key, or enter the address of your own server. That second option is generally awesome. One catch from the code: the address has to use https, and addresses inside your home network are blocked, so a server that is only reachable at home won't work as it is.

## Live transcription in German

This is where it got weaker for me. For live text on the phone, the app offers NVIDIA's Nemotron 3.5 for many languages, plus an English-only version. In German it got some words wrong and missed others. The accuracy was rather low. OneMira says the live text trades accuracy for speed, and that a full offline pass over the recording afterwards is more accurate.

There are other local models, such as Parakeet and Whisper, but only for after the recording. One of them might handle German better. It doesn't help me much, though: for privacy reasons I'd rather have only the live text and no recording at all. A choice of live models would be my first wish.

## So where do the words go?

I didn't want to take "local" on faith, so I had an AI assistant take the Android app (version 1.0.7) apart and read its code. The AI assistant read the code, so this is strong evidence and not proof.

**The good news: nothing malicious turned up.** There were no trackers and no advertising kits, and no path was found that sends audio, notes or keys to OneMira. Without a key of your own, recordings and text stay on the phone and the recorder.

| What | Where it goes | When |
|---|---|---|
| Audio | the speech service you chose | only with your key and a cloud speech model |
| Transcripts, notes, names | the AI service you chose | when you ask for an AI note, and for the wiki update after it |
| Your IP address | Google Play, OneMira's firmware server, Hugging Face or ModelScope | update checks and speech model downloads |

Four things are worth knowing before you add a key:

1. **Older recordings go along.** If you pick a cloud speech model, recordings that have no transcript yet are queued for upload too, not only new ones. The analysis found no hint about that in the app.
2. **One switch is not enough.** With "Use Past Meeting Context" off, the wiki update can still let the AI read pages made from earlier notes. Turn off "Auto-update Wiki after AI Note" as well, and don't start a wiki update by hand.
3. **Pictures linked in notes load by themselves.** The server they come from then sees your IP address.
4. **Google Play says "no data collected".** That fits what the code shows about OneMira itself. It doesn't tell you about the AI services you can connect.

What I can't tell you: what the recorder's own firmware does, what the iPhone app does, and what the AI services do with your data.

The full report has every network request, all permissions and the method: **[Technical report (PDF)](/assets/uploads/onemira-1.0.7-technical-report.pdf)**.

## Can I just let it run? Not in Germany

*I'm not a lawyer and this is not legal advice.*

The short version: ask first.

- **Recording in secret is a crime.** [Section 201 of the German Criminal Code](https://www.gesetze-im-internet.de/stgb/__201.html) covers recording somebody's private words without permission. The penalty is a fine or up to three years in prison, and even the attempt is punishable. The C1 stores audio, so this applies directly.
- **"But I only want the live text" is not a safe way out.** If no audio were stored at all, section 201 might not apply. That is unclear, and it doesn't help here, because the C1 stores the audio.
- **The right to your own spoken word goes further.** It comes from the [constitution's](https://www.gesetze-im-internet.de/gg/art_2.html) protection of personality. The Constitutional Court applied it to a [secret tape recording](https://www.servat.unibe.ch/dfr/bv034238.html) in 1973. In 2003 the Federal Court of Justice ([XI ZR 165/02](https://dejure.org/dienste/vernetzung/rechtsprechung?Text=XI+ZR+165/02)) rejected a witness who had secretly listened in on a phone call, with no recording involved. As I read it, a secret live transcript has the same problem.
- **At work, data protection comes on top.** The GDPR has an [exception for purely private use](https://dsgvo-gesetz.de/art-2-dsgvo/). Meetings and customer calls don't fall under it, so you need a legal basis, such as consent, and you have to tell people beforehand.

With permission, all of this gets easy. "Mind if I let this take notes?" takes three seconds.

## Verdict

**Good:** the look, the turning disc, the price, local by default, your own AI server if you want one.

**Not so good:** the stiff button, German live transcription, and the two privacy switches that should be one.

I like the idea a lot: a button, a disc, and text that doesn't have to leave my phone. If OneMira adds a better live model for German and says clearly that older recordings go along to the cloud, there is little left to complain about. The battery gets its own update after a few days of real use.

*Written with the help of AI, checked by me.*
