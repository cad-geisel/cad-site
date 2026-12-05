# Conversations About Death — website

The website for the Conversations About Death student group at Geisel.
It is one single file, `index.html`. That file is the whole site.

You do not need to know how to code. Everything you would want to
change is marked with `EDIT HERE` inside `index.html`, with plain
instructions next to each spot.

## How to edit the site (from any web browser)

1. Open this repository on github.com and click `index.html`.
2. Click the pencil icon (top right of the file) to edit.
3. Search the page for `EDIT HERE`. The sections are:
   - **HERO** — the big question and intro line on the opening screen.
   - **WHY WE MEET** — the paragraphs on the home page.
   - **UPCOMING** — the next event (and the past-sessions archive below it).
   - **RESOURCES** — the books, articles, films, and podcasts list.
   - **CONNECT FORM** — the Google Form link for questions/feedback
     (near the bottom, in the script).
4. Make your change, then scroll down and click `Commit changes`.
5. Wait about a minute. The live site updates on its own.

## The two kinds of links you paste

Almost everything is text you type in. Only two things are links from
other tools:

- **Event RSVPs → SignUpGenius.** Each upcoming event has its own RSVP
  button. Paste that session's SignUpGenius link into the button's
  `href="..."` inside that event's block.
- **Connect questions form → Google Forms.** One Google Form collects
  questions and feedback. Paste its embed link into `CONNECT_FORM_URL`
  near the bottom. (In Google Forms: Send → the `< >` embed tab → copy
  the link inside `src="..."`, ending in `/viewform?embedded=true`.)

## Adding an event

In the UPCOMING section, copy one `<div class="ev">` block, fill in the
date, title, speaker, and description, and paste the SignUpGenius link
into the RSVP button.

## Retiring a finished event

Move its block down into the PAST SESSIONS list (newest first) and
delete the RSVP button line. Past events are a record only, no RSVP.

## Where the site lives

- Hosted free on GitHub Pages. Nothing to pay, nothing to renew.
- The live address is under this repo's Settings → Pages.

## Handing this off

When you graduate, pass the login for the GitHub account that owns this
repository to whoever takes over. Keeping it a group-owned account
makes this easy.
