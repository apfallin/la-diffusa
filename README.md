# La Diffusa

**la «biblioteca» diffusa / das verteilte Bücherregal / the distributed bookshelf**

A distributed neighbourhood bookshelf for Berlin: books in foreign languages, lent between neighbours, Kiez by Kiez.

👉 **Live site:** <https://apfallin.github.io/la-diffusa/>

## Why

Berlin's public libraries are excellent, but they carry very few international titles — especially children's books in their original languages. La Diffusa fills that gap: neighbours lend each other the books the libraries don't have, and meet each other in the process.

## How it works

1. **Offer or search** — open the site, tap *＋ Offri un libro* / *＋ Cerco un libro* and fill the short form (title and author are enough; an ISBN helps). Every proposal goes through a quick human review before joining the catalogue.
2. **Find a book** — browse the shelf by covers, filter by type (offers/wishes), age group, genre and language, or let the dice surprise you.
3. **Ask for a loan** — one tap on the book's page. The lender sees a simple queue with one head at a time and answers *Presto* / *Non adesso*. Contact details are shared only after the lender accepts; nothing is ever published on the site.
4. **Borrow & return** — every loan is recorded in your account, and gentle automatic reminders ask for its return. How long to keep a book and where to meet is up to the two of you.

An account is free and light: just your email, a sign-in link, no password. Everything runs from the phone, with nothing to install.

## Principles

- **Neighbourhood first** — the catalogue is organised around Kieze; the beta starts with one of them and grows from there.
- **No names on the site** — books are offered *by a neighbour of <Kiez>*; your contact details stay private and are only shared for a concrete loan, with your consent.
- **No books lost** — a loan registry with friendly reminders, so lending stays effortless and nothing disappears.
- **All ages, all languages** — from picture books to novels, with dedicated age brackets for children and teens.
- **Lightweight by design** — a single self-contained HTML file, no build step, no cookies, no tracking, hosted on GitHub Pages.

## Tech

- Single-file static site (HTML + CSS + JS, inline) published on GitHub Pages.
- Accounts with a passwordless sign-in link; offers, wishes, loans and the request queue live in a hosted Postgres database with row-level security, checked by human moderation before publication.
- Transactional emails (reminders, notifications) are sent sparingly: the system is designed not to bombard people.
- Book covers come from the [Open Library](https://openlibrary.org) API, with a graceful illustrated fallback when no cover exists.
- Trilingual interface: Italiano / Deutsch / English, with dark mode ("night shelf"), FAQ and an Impressum & Datenschutz section.

## Scope

La Diffusa is in beta and currently limited to one Berlin neighbourhood (Moabit); other Kieze will follow, one at a time. The data model already carries *Kiez + city*, so new areas can be seeded without changes to the site.
