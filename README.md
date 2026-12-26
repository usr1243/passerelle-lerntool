# Passerelle Lerntool

Planen, üben und wiederholen für die Schweizer Passerelle-Prüfung, alles auf einer Seite. Kostenlos und ohne Konto nutzbar.

_Plan, practise and revise for the Swiss Passerelle exam on one page. Free, and you do not need an account._

![Startseite des Lerntools mit erfundenem Namen und Datum](docs/screenshot.png)

Ausprobieren / try it: [usr1243.github.io/passerelle-lerntool](https://usr1243.github.io/passerelle-lerntool/)

## Deutsch

### Problem

Mit der Passerelle kommt man nach der Berufs- oder Fachmaturität an die Universität. Dafür lernt man in kurzer Zeit viel Stoff in mehreren Fächern. Der Plan steht dann im Kalender, die Karten sind in einer App, die Zusammenfassungen irgendwo auf dem Laptop.

### Lösung

Das Lerntool bringt das zusammen. Es zählt die Tage bis zur Prüfung, macht daraus einen Plan für heute und legt Karteikarten dann wieder vor, wenn man sie zu vergessen beginnt. Aus eigenen Notizen erstellt eine KI auf Wunsch Zusammenfassungen, Karten und Quizfragen.

Man kann sofort anfangen. Alles wird im Browser gespeichert und geht auch ohne Internet. Wer auf mehreren Geräten lernt, kann sich mit einem Link per E-Mail anmelden, dann gleichen sich die Geräte ab.

### Wie es gebaut ist

- Die App ist eine einzelne HTML-Datei ohne Framework und lässt sich auf den Startbildschirm legen.
- Wann eine Karte wiederkommt, berechnet das Verfahren SM-2.
- Anfragen an die KI laufen über einen eigenen kleinen Server (Cloudflare Worker), der den Schlüssel verwahrt und die Zahl der Anfragen begrenzt.
- Für die freiwillige Anmeldung und den Abgleich ist Supabase zuständig.

## English

### Problem

The Passerelle exam lets people with a vocational or specialised baccalaureate go to university. You study a lot of material in several subjects in little time. The plan ends up in a calendar, the flashcards in an app and the summaries somewhere on a laptop.

### Solution

The study tool puts these in one place. It counts the days to the exam, turns them into a plan for today and brings flashcards back when you are about to forget them. If you like, an AI model makes summaries, cards and quiz questions from your own notes.

You can start right away. Everything is stored in your browser and works offline. If you study on several devices, you can sign in with a link sent by email, and the devices stay in sync.

### How it is built

- The app is a single HTML file without a framework. You can add it to your home screen.
- The SM-2 method decides when a card comes back.
- AI requests go through a small server of my own (Cloudflare Worker), which keeps the key and limits the number of requests.
- Supabase handles the optional sign-in and the sync.
