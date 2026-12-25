---
title: learning japanese on a gaming handheld
---

### [[index|supaiku dot com]]

<h1 onclick="document.getElementById('darkmode-toggle').click();">
learning 日本語 on a gaming handheld
</h1>


--------------------------------------------------------------------------------
> i recently got myself an [ayn
> thor](https://www.ayntec.com/products/ayn-thor), 3ds-like handheld that runs
> android.
>
> this post documents some of the tweaks i've made to it and how i use it to 
> learn japanese.
--------------------------------------------------------------------------------

![ayn thor dual-screen japanese study setup](./assets/thor-setup.jpg)

> pictured: chrono trigger on the top screen, gemini on the bottom

## text segmentation has gotten really good

ever since i started learning japanese, i've always been in a bit of a bind
with the state of software. since OCR mostly sucked, i've never been able to
really use anything reliably besides [yomitan](https://yomitan.wiki/), which
only really works on the web, and not exactly where i want to spend most of my
time doing stuff in japanese (that would be music, games and books (sometimes
pdfs)).

i've yearned for something like a universal OCR engine for a while, but:
- the models themselves weren't really good (we're talking 2018 machine learning)
- the software is also not really good (there's maybe a couple hundred people
  doing active work period in this space)

so interest dwindled, and eventually other things in life took precedence.

recently though (within the past 2 or 3 years), i've noticed both of these
things got addressed:
- [manga-ocr](https://github.com/kha-white/manga-ocr), the most blazingly good
  OCR model for japanese got released.
- llm agents made writing software a lot easier, which resulted
  [this](https://github.com/Anurag-Raut/Gaten) app that i really like.

and so, after my long hiatus from learning japanese, i took a dive back in.

--------------------------------------------------------------------------------

## computer use has come a **long** way since GPT-2

if there is one thing that is a biggest blocker for me when it comes to using
language learning tooling, is the fact that i have to configure the damn
things.

no flack to any of these wonderful people, but by god these things are terrible
to set up and use.

no fear, becauase with the advent of [LLMS RELEASED IN THE PAST 12
MONTHS](https://geohot.github.io/blog/jekyll/update/2025/12/18/computer-use-models.html),
and [ADB](https://developer.android.com/tools/adb), **I NEVER HAVE TO FIDDLE
WITH ANDROID CONFIGURATIONS EVER AGAIN**.

simply turn on USB-debugging, plug it into your favorite agent, and tell it to
do the thing and it will **basically just do it**.

so the instant the thor hit my door, i plugged it in. told it to copy over my
games, and set up some tooling and went at it.

![agent controlling the ayn thor over adb](./assets/adb-agent.png)

--------------------------------------------------------------------------------

## in late 2026, software is basically a form of fluid

so as much as i like base Gaten, i had a bunch of qualms with it, which all
boil down to the following:
- it wasn't made for me, nor my device.
- the developer probably isn't paid to do performance engineering on this thing.

so i swarm megacooked it for about 2 hours. and out came a [personal
fork](https://github.com/spikedoanz/saten), which is multiple times faster
[^1], has every feature i could and might ask for, uses a better OCR model and
is hand tuned [^2] for each device that i install it on.

| before (gaten) | after (saten) |
| :---: | :---: |
| ![base gaten lookup overlay](./assets/gaten-before.jpg) | ![saten overlay on chrono trigger](./assets/chrono-trigger.jpg) |

> notice how the popup for Gaten takes up the entire screen

about a year ago, i totally would have paid hard earned cash for this kind of
thing, and i don't think i'm quite used to actually personalized software of
this variety until quite recently.

--------------------------------------------------------------------------------

## large language models are the greatest education tool ever invented

back in the dark ages (before usable LLMs), your options for immersing yourself
in a language are:
- move to the country where people spoke it
- pay an exhorbitant amount for classes [^3]
- spend a decade self studying

and you would maybe get somewhere. i don't know, japanese is my third language,
and i have a long list of stories both personal and anecdotal of things ...
just not working, even after a decade.

not that someone wouldn't become __proficient__ at the language. i think basically
everyone can become proficient at any language after 2-3 years. but __fluency__
is a whole other matter: to be able to think and reason natively in a foreign
language is an extremely high bar.

around 2024 was my first wow moment at using LLMs for language learning [^4]. i
experimented with having the model correct me on the fly and talk to me in a
variety of styles. i initially struggled because the model talked to me as if i
actually knew japanese (i don't), but then i asked it to
もっと簡単にしてください[^5] and i noticed i could start reading now! this was
remarkable! the kind of granularity available, even back then, was mind
blowing. i know that as a teacher, the ability to have this much range while
teaching language to someone who doens't know it very well was incredibly rare.
and so to have this available on a tap. i knew that language learning was going
to change forever [^6].

--------------------------------------------------------------------------------

## without further ado, the setup

hardware: AYN Thor Max

software: [saten](https://github.com/spikedoanz/saten), [gemini
app](https://play.google.com/store/apps/details?id=com.google.android.apps.bard&hl=en_US),
and a few fully vibe coded utility apps:
- stuff to take and move screenshots conveniently.
- onboard transcription and subtitle utilties.

![ayn thor dual-screen japanese study setup](./assets/thor-setup.jpg)

the workflow is as follows:
1. do anything at all in japanese
2. when encountering something i don't understand, if it is:
- vocabulary: click the circle button on the side, get furigana a dictionary
  lookup in one tap
- semantic: hit the screenshot button, which is instantly pasted into the
  gemini window. then hit the voice button and ask it **whatever question i
  pleased, in whatever format i wished, in whatever language i'd like the model
  to respond in**.
- optionally send whatever i find noteworthy into
  [anki](https://apps.ankiweb.net/)
3. repeat
4. (optional but not optional): do my anki

this is about as de-blocked of an experience that i could possibly have with
language learning.

will update this post with more updates as they come along.

--------------------------------------------------------------------------------

[^1]: tinygrad opencl backend my beloved <3
[^2]: by an llm hooked into said device.
[^3]: i would know, i'm a licensed ESL teacher. try paying 200 bucks
    (equivalent) per lesson for a year?
[^4]: it was claude opus 3. rest in peace.
[^5]: translation: "please make it simpler"
[^6]: and boy was i happy to be out of that career path.
