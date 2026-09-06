# 🌱 Passerelle Lerntool

**Für die Schweizer Passerelle-Prüfung muss man in kurzer Zeit viel Stoff über mehrere Fächer bewältigen — meist verstreut über fünf Apps und Zettel. Dieses Tool bringt alles zusammen: Stoff-Planung, Karteikarten mit Spaced Repetition, Pomodoro und einen KI-Lernassistenten. Kein Login, läuft offline.**
_The Swiss "Passerelle" exam means covering a lot of material across several subjects fast — usually scattered across five apps and paper notes. This tool brings it all together: study planning, spaced-repetition flashcards, Pomodoro and an AI study assistant. No login, works offline._

![Screenshot](docs/screenshot.png)

**Live:** https://usr1243.github.io/passerelle-lerntool/passerelle_lerntool.html

---

## 🇩🇪 Deutsch

### Das Problem
Für die Passerelle (die Ergänzungsprüfung, die Berufsmaturanden den Zugang zur Uni öffnet) muss man in kurzer Zeit sehr viel Stoff in mehreren Fächern bewältigen. Generische Lern-Apps kennen weder die Fächer noch den Prüfungsdruck, und der Lernalltag verteilt sich auf Kalender, Karteikarten-App, Timer und lose Zusammenfassungen.

### Die Lösung
Ein Lernwerkzeug speziell für die Passerelle, das den Lernalltag an einem Ort begleitet: Countdown bis zur Prüfung, Tagesplan, Karteikarten mit **Spaced Repetition (SM-2)**, Pomodoro-Timer, Fortschritts-Rückblick und ein KI-Assistent, der aus eigenem Stoff Zusammenfassungen, Karteikarten und Quizfragen generiert. Motiviert statt zu überfordern und ohne Hürde: kein Konto, sofort startklar, auch offline als PWA.

### Wie funktioniert es?
- **Frontend:** Single-File-Web-App (Vanilla JS) als **PWA** — installierbar, offline nutzbar, Daten lokal.
- **Spaced Repetition:** SM-2-Algorithmus plant Wiederholungen je Karte.
- **KI-Assistent:** ein **Cloudflare Worker als Proxy** zur Groq-API generiert Zusammenfassungen / Karteikarten / Quiz. Der API-Key liegt ausschließlich als Server-Secret (`wrangler secret`), nie im Client.
- **Härtung:** Rate-Limiting und Origin-Check im Worker.

## 🇬🇧 English

### The problem
The Passerelle (the supplementary exam that lets vocational-baccalaureate holders enter university) means covering a lot of material across several subjects in little time. Generic study apps know neither the subjects nor the exam pressure, and daily studying ends up spread across a calendar, a flashcard app, a timer and loose summaries.

### The solution
A study tool built specifically for the Passerelle that supports daily studying in one place: a countdown to the exam, a daily plan, flashcards with **spaced repetition (SM-2)**, a Pomodoro timer, a progress review, and an AI assistant that turns your own material into summaries, flashcards and quiz questions. It motivates rather than overwhelms and works with zero friction — no account, instantly ready, offline-capable as a PWA.

### How it works
- **Frontend:** single-file web app (vanilla JS) as a **PWA** — installable, offline, data stored locally.
- **Spaced repetition:** an SM-2 algorithm schedules per-card reviews.
- **AI assistant:** a **Cloudflare Worker proxy** to the Groq API generates summaries / flashcards / quizzes. The API key lives only as a server secret (`wrangler secret`), never in the client.
- **Hardening:** rate limiting and origin checks in the Worker.

---

## Tech
`Vanilla JS / PWA` · `Cloudflare Workers` · `Groq API` · `SM-2 Spaced Repetition` · `GitHub Pages`
