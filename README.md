# 🌱 Passerelle Lerntool

**Lern-Web-App für die Schweizer Passerelle-Prüfung — Stoff-Planung, Karteikarten mit Spaced Repetition, Pomodoro und ein KI-Lernassistent. Kein Login, läuft offline.**
_Study web app for the Swiss "Passerelle" exam — study planning, spaced-repetition flashcards, Pomodoro and an AI study assistant. No login, works offline._

![Screenshot](docs/screenshot.png)

**Live:** https://usr1243.github.io/passerelle-lerntool/passerelle_lerntool.html

---

## 🇩🇪 Deutsch

### Was ist das?
Ein Lernwerkzeug speziell für die Passerelle (die Ergänzungsprüfung, die Berufsmaturanden den Zugang zur Uni öffnet). Es begleitet den Lernalltag: Countdown bis zur Prüfung, Tagesplan, Karteikarten mit **Spaced Repetition (SM-2)**, Pomodoro-Timer, Fortschritts-Rückblick und ein KI-Assistent, der aus eigenem Stoff Zusammenfassungen, Karteikarten und Quizfragen generiert.

### Warum habe ich das gebaut?
Für die Passerelle muss man in kurzer Zeit sehr viel Stoff in mehreren Fächern bewältigen. Generische Lern-Apps kennen weder die Fächer noch den Prüfungsdruck. Ich wollte ein Tool, das genau auf diese Prüfung zugeschnitten ist, motiviert (statt zu überfordern) und ohne Hürde funktioniert — kein Konto, sofort startklar, auch offline als PWA.

### Wie funktioniert es?
- **Frontend:** Single-File-Web-App (Vanilla JS) als **PWA** — installierbar, offline nutzbar, Daten lokal.
- **Spaced Repetition:** SM-2-Algorithmus plant Wiederholungen je Karte.
- **KI-Assistent:** ein **Cloudflare Worker als Proxy** zur Groq-API generiert Zusammenfassungen / Karteikarten / Quiz. Der API-Key liegt ausschließlich als Server-Secret (`wrangler secret`), nie im Client.
- **Härtung:** Rate-Limiting und Origin-Check im Worker.

## 🇬🇧 English

### What is it?
A study tool built specifically for the Passerelle (the supplementary exam that lets vocational-baccalaureate holders enter university). It supports daily studying: a countdown to the exam, a daily plan, flashcards with **spaced repetition (SM-2)**, a Pomodoro timer, a progress review, and an AI assistant that turns your own material into summaries, flashcards and quiz questions.

### Why I built it
The Passerelle means covering a lot of material across several subjects in little time. Generic study apps know neither the subjects nor the exam pressure. I wanted a tool tailored to exactly this exam, that motivates rather than overwhelms, and that works with zero friction — no account, instantly ready, offline-capable as a PWA.

### How it works
- **Frontend:** single-file web app (vanilla JS) as a **PWA** — installable, offline, data stored locally.
- **Spaced repetition:** an SM-2 algorithm schedules per-card reviews.
- **AI assistant:** a **Cloudflare Worker proxy** to the Groq API generates summaries / flashcards / quizzes. The API key lives only as a server secret (`wrangler secret`), never in the client.
- **Hardening:** rate limiting and origin checks in the Worker.

---

## Tech
`Vanilla JS / PWA` · `Cloudflare Workers` · `Groq API` · `SM-2 Spaced Repetition` · `GitHub Pages`
