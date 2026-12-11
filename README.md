# MathRacing — Live Demo

![Main menu](screenshots/01-menu.png)

MathRacing is an offline-first mathematics racing game for Malaysian Year 1 and Year 2 pupils (KSSR), built for 2 to 5 pupils sharing one touchscreen in the classroom.

![Live race: two pupils answering at the same time](screenshots/04-race.png)

Pupils race side by side, each answering picture-count questions on their own panel while a seeded shared blueprint keeps the race fair. Cars cruise on their own, correct answers give a boost, and gentle hints appear privately after mistakes — never as punishment.

![Results and standings](screenshots/05-results.png)

## Play the demo

Open https://azrinfreeman.github.io/mathracing-demo/ in a browser (landscape recommended), choose Soalan, Pemain and Sedia, then race. It works fully offline after the first load, on tablets, smartboards and phones in landscape.

![Setup: questions and levels](screenshots/02-questions.png)

![Setup review before the race](screenshots/03-ready.png)

## Highlights

- One shared touchscreen for 2-5 pupils, with per-pupil multi-touch panels that can never cross-talk.
- Every question is a picture to count with one whole-number answer, aligned to KSSR Year 1-2 topics.
- Deterministic seeded races: the same seed deals the same questions, and exact cruise tie-breaks decide photo finishes.
- Teacher evidence (attempts, hints, support, per-standard counts) is stored only on the device and exportable as CSV.
- Privacy by design: no accounts, no network calls during play, and pupil names are never persisted in settings.
- Also packaged as an Android APK (Capacitor) for classroom devices with no internet.

## Technology

TypeScript, Phaser 4, Vite PWA (service-worker precache, works offline), IndexedDB evidence store, bundled CC0 audio, Vitest + Playwright test suites.

## About this repository

This repository is the public **demo build** created for portfolio purposes: it contains only the compiled web app (the `dist/` output), this README, and screenshots. The full MathRacing source code is private. The demo itself is the real game — no data you enter leaves your browser, and deleting the site data removes everything.
