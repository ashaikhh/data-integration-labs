## AI Usage

## 21-10-2026 · Lab 04, Task 1: Agent setup

- **Tool und Modell:** Claude (Anthropic), Claude Opus 5.5, as a tutor; tested agent: GitHub Copilot in VS Code (Copilot Fusion)
- **Prompt:** Step-by-step guidance for setting up Copilot and testing its permissions; help with a broken settings.json.
- **Übernommen:** Structure of the setup.md table and the wording of the answers.
- **Geändert:** All answers are based on my own tests in a throwaway repository.
- **Abgelehnt:** –
- **Geprüft:** Each claim with my own screenshots and `git status`.

## 30-10-2026 · Lab 01, Task 2: Lab repository

- **Tool und Modell:** Claude (Anthropic), Claude Opus 5.5
- **Prompt:** Bitte um eine Schritt-für-Schritt-Anleitung für Task 2, plus Fragen zu Lizenz, relativen Links und Linktexten.
- **Übernommen:** Aufbau der README (Titel, Links, Lab-Tabelle, Abschnitt Licence) und die Reihenfolge der Schritte.
- **Geändert:** Links und Texte auf mich angepasst, Linktexte schöner gemacht.
- **Abgelehnt:** –
- **Geprüft:** Lizenz-Anzeige (⚖️ MIT license) unter „About“ kontrolliert, alle Links in der README angeklickt.

## 23-10-2026 · Lab 01, Task 1: Profile README

- **Tool und Modell:** Claude (Anthropic), Claude Opus 5.5
- **Prompt:** „hilf schritt vor schritt die Übung zu machen“ und „welche andere interesse kann man nennen?“
- **Übernommen:** Grundstruktur der Profil-README (Überschrift, Liste, Link).
- **Geändert:** Name, Studiengang und Interessen auf mich angepasst.
- **Abgelehnt:** –
- **Geprüft:** Preview angesehen und unter https://github.com/USERNAME kontrolliert, dass die README im Profil erscheint.

## 24.11.2026 · Lab 04, Tasks 4-7: Pair Work 

- The AI use of Tasks 2 to 7 is logged in our pair's repository: [co2-pipeline/AI_USAGE.md](https://github.com/HafssaZainou/co2-pipeline/blob/main/AI_USAGE.md)

## 27-11-2026 · Lab 04, Task 8 

- Claude (Opus 5.5) drafted the sentences of labs/04/README.md from my experiences in the lab; I checked that every example happened as described.

## 04-12-2026 · Lab 05, Part A: NHL scraper

- **Tool und Modell:** Claude (Anthropic), Claude Opus 5.5, as a tutor
- **Prompt:** Step-by-step guidance for Tasks 1–5; code outlines with a comment on each line.
- **Übernommen:** The structure of `fetch`, `get_page`, the loop, `parse_page` and the checks.
- **Geändert:** I filled in the selectors and URL patterns that I had found myself in DevTools, typed all code myself and fixed my own errors (wrong selector, `crawl-delay` instead of `crawl_delay`).
- **Abgelehnt:** –
- **Geprüft:** robots.txt and the FAQ myself, two runs (second run: 0 downloads), all `assert` checks, read_html against the CSV, three random rows against the browser.

## 06-12-2026 · Lab 05, Parts B and C: Oscar API and source check

- **Tool und Modell:** Claude (Anthropic), Claude Opus 5.5, as a tutor
- **Prompt:** Step-by-step guidance for Task 6 and the eight questions of Task 7; code outlines with comments.
- **Übernommen:** The structure of `get_films` and the checks; the wording of the answers in `SOURCE_CHECK.md`, drafted from what I found.
- **Geändert:** I found the hidden API in the Network tab, the year links and the number of items myself; I checked ffa.de, its robots.txt and its legal notice myself and chose the verdict.
- **Abgelehnt:** –
- **Geprüft:** Second run without downloads, 87 films against the 87 items in the heading, the Best Picture winners in the JSON.