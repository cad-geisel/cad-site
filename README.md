# Conversations About Death — website

This is the website for the Conversations About Death student group at
Geisel. It is one single file, `index.html`. That file is the whole site.

You do not need to know how to code to run this site. Everything you
would want to change is marked with `EDIT HERE` inside `index.html`,
with plain instructions next to each spot.

## How to edit the site (from any web browser)

1. Open this repository on github.com and click `index.html`.
2. Click the pencil icon (top right of the file) to edit.
3. Find the section you want to change. Search the page for `EDIT HERE`.
   The `EDIT HERE` sections are:
   - **RESOURCES** — the books, articles, films, and podcasts list.
   - **WHY WE MEET** — the blurb on the home page.
   - **UPCOMING EVENTS** — the schedule, and the past-sessions archive.
   - **CONNECT FORM** — the Google Form link for questions/feedback
     (near the bottom of the file).
4. Make your change, then scroll down and click `Commit changes`.
5. Wait about a minute. The live site updates on its own.

## The two kinds of links you will paste

Almost everything on the site is just text you type in. Only two things
are links from other tools:

- **Event RSVPs → SignUpGenius.** Each event has its own RSVP button.
  Paste that session's SignUpGenius link into the button's `href="..."`
  inside that event's block. There is a ready-to-copy event TEMPLATE in
  the UPCOMING EVENTS section.
- **Connect questions form → Google Forms.** One Google Form collects
  questions and feedback. Paste its embed link in the CONNECT FORM spot
  near the bottom. (In Google Forms: Send → the `< >` embed tab → copy
  the link inside `src="..."`.)

## Adding an event

1. In the UPCOMING EVENTS section, copy the TEMPLATE block.
2. Fill in the date, title, time/location line, and description.
3. Paste the SignUpGenius link into the RSVP button.

## Retiring a finished event

Move its block down into PAST SESSIONS (newest first), and delete the
RSVP button line. Past events are a record only, with no RSVP.

## Where the site lives

- The site is hosted free on GitHub Pages.
- The live address is shown in this repo under Settings → Pages.
- There is nothing to pay and nothing to renew.

## Handing this off

When you graduate, pass on the login for the GitHub account that owns
this repository to whoever takes over. That account is the only thing
the site depends on. Keeping it a group-owned account (rather than a
personal one) makes this easy.
