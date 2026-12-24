# TASK — the voice of a node

One native element that says words aloud for every other element: the last answer of an assistant read to somebody who is driving, a reminder, a text of an article.

## What comes in and what goes out

`provides: "voice"`. Short words are answered at once, a long text is a job:

- `POST /api/say { text, lang?, voice?, speed? }` → the sound itself (`audio/mpeg`), beginning to play before the whole of it is ready. Up to 1,000 characters.
- `POST /api/jobs { tool: "voice", key, input: { text, lang?, voice? } }` → the result `{ file, seconds, characters }`: a link to the sound, never the sound inside the answer.
- `GET /api/voices?lang=` → `[{ id, name, lang, gender, sample }]`, and `PUT /api/voice { voice }` — the voice this caller speaks with from now on.

The same text with the same voice is not paid for twice: its sound is kept for 30 days for that caller alone.

## How it is built

- **ElevenLabs** first. Read on 24 December 2026: `POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}` (elevenlabs.io/docs/api-reference/text-to-speech/convert), the list of voices — `GET /v2/voices` (…/voices/search), the models and their limits — elevenlabs.io/docs/overview/models. Which model speaks is ONE line of settings, chosen by a comparison you make: quality in Russian, English and Spanish, the time to the first sound, the price.
- **The maker stands behind one interface** (`speak`, `voices`), so that a second one can be added with no change for the callers.
- **What is read aloud is prepared by code**: no Markdown marks, no emoji, no long links («a link» in the person's language); times, dates and sums as a person says them.
- A small page of the element: choose a voice, hear a sample, see how many characters went this month.

## Laws of this element

- The key is the caller's own, given once in the node's window.
- Only ready voices of the service. A voice is never cloned: not from a file, not from a link, not on request.
- A text is somebody's private talk: never in a log; the kept sound is opened by its own caller only.
- Nothing speaks by itself: a sound is made by a press or an order of the caller, never by a timer of this element.

## Done when

1. One answer of an assistant in Russian, English and Spanish: the first sound within 1.5 seconds (measured), every word said, times and prices said rightly; listened to by a person.
2. The same text asked twice: one paid request.
3. A text of 20,000 characters: one job, one file, no gaps where the pieces meet; killed in the middle, it goes on and pays for no piece twice.
4. Negatives: no key, a wrong key, finished characters, an unknown voice, an empty text — each in its own words.
5. Two callers: each its own key, voice, sounds and count; one cannot open the other's file.
6. The sound plays on an iPhone and on Android inside Telegram.

## The contract every instrument of a node keeps

This repository is born from `fractera-native-item-starter` and already carries the contract; read `README.template.md`, «Jobs» and «Callers», and `lib/jobs/jobs.mjs` before the first line.

- Work that takes longer than a second is a JOB: `POST /api/jobs { tool, key, input }` → `{ ok, key, state, ready? }`, `GET /api/jobs/<key>`, `DELETE /api/jobs/<key>`. The same key asked twice is one job, and nothing is done twice.
- The instrument itself is one line of `lib/jobs/tools.mjs`: `{ check, run, seats }`. Its word stands in the passport's `provides` (`npm run test:jobs` holds the two together).
- 🔒 The power may go off at any moment. Before an act outside write down that it is about to happen (`keep`), and, begun again, first ask the outside world whether it was done.
- Whoever calls pays with its own key and sees only its own jobs. The caller is known by the key in `X-Node-Key`, never by the request. A key is never in the code, a log, an answer or git.
- No key — an answer in words with the way to add it (412 `no_caller_key`), never an empty result.
- Asleep by default: `power { "default": "off", "wakeOnCall": true }`. A node may be a small server: nothing heavy runs while nobody calls.
- A foreign service is used by its own documents and terms, read at the source on the day of the work. The link and the date stand beside every number you rely on.

## How to work here

- Small commits, in English. `npm install`, then `npm run prebuild` is green before every push; a guard is mended, never switched off.
- One proof is not enough: each line of «Done when» is shown by a test AND by a live run, and each has its negative.
- Do not touch: the sign-in, the instruction `CLAUDE.md`, `lib/jobs/jobs.mjs`, the guards. Something in them stands in your way — write it into `QUESTIONS.md` and go on with the rest.
- Not decided here, so ask in `QUESTIONS.md`: money, a new outside service, anything that writes to people.
- A step is over — a line in `PROGRESS.md`: what works, how it was proven, what is next. The node's main agent reads these two files, accepts the work, gives it a tag and puts it on the servers.
