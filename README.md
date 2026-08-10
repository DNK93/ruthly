# Ruthly — prototype

Created by DNK · Idea by DNK

A working front-end prototype of the family archive. Every page from the mockup is here, plus the privacy rules we worked out. Data lives in the browser's localStorage — no backend yet.

## Run it

Unzip and open `index.html`. That's it, no build step.

For GitHub Pages: push the folder contents to a repo, turn Pages on, done. It's plain HTML/CSS/JS.

**Log in with:** `demo@ruthly.app` / `ruthly123` — opens the Okafor family with six generations already recorded. Or create your own account, which starts you as a single person with an empty tree.

## Pages

| File | What it does |
|---|---|
| `index.html` | Login and signup |
| `dashboard.html` | Counts, recent activity, birthdays, pending contact requests, quick actions |
| `tree.html` | Tree by generation, generations list, branches; couples grouped with marriage/divorce dates; confirm relationships |
| `profile.html` | One person — about, family, gallery, stories, timeline, documents. Handles locking and consent |
| `members.html` | Sortable list of everyone with their relationship to you |
| `gallery.html` | Albums, upload with resize, attach a photo to a person |
| `stories.html` | Stories and messages to descendants, plus interview prompts |
| `timeline.html` | Births, marriages, divorces, deaths and custom events, merged and sorted |
| `related.html` | "How we're related" — finds the path and names the relationship |
| `documents.html` | Evidence, labelled by strength (government / family / testimony) |
| `discover.html` | Search and cousin suggestions, contact by request only |
| `dna.html` | Deliberately not built — explains why |
| `settings.html` | Account, privacy, family, notifications, export/import, plan |

## Structure

```
assets/data.js    storage layer + family graph model + seed data
assets/app.js     shell, icons, relationship engine, helpers
assets/forms.js   add-person, guardian consent, contact request modals
assets/style.css  everything visual
```

Every page talks only to `RU.*` (data) and `APP.*` (UI). When the Node/Postgres backend is ready, replace the bodies of the `RU.*` methods with API calls and the pages don't change.

## What's real vs. what's a placeholder

**Real and working:**
- The family graph — parents, children, spouses, siblings, adoption alongside biology, divorce kept on the record with both dates
- Generations counted by parent-child depth, not by years. Someone who married in with no parents recorded sits beside their spouse instead of at the top of the tree
- Relationship path-finding: direct lines, siblings, aunts/uncles/nephews/nieces with "great" prefixes, and cousins with degree and removal (tested against 16 cases)
- Weakest-link warning: a relationship answer is flagged when any parent link in the chain is unverified
- Verification levels, with two independent confirmations promoting unverified → family-confirmed
- Living-person locking, guardian consent for minors with a consent log, contact requests routed to guardians
- Photo upload with resize, gallery, albums, profile photos
- Export and import the whole archive as JSON

**Placeholder / needs the backend:**
- Auth. Passwords sit in the browser in plain text. This is the first thing to replace.
- Invitations don't send.
- Audio and video upload. Stories are typed for now.
- Storage caps out around 5MB total, so a few dozen photos.

## Known limits

- localStorage is per-browser. Two people can't share an archive yet — that's the backend's job.
- Clearing browser data erases everything. Use the export button.
- Cousin suggestions come from the tree, not DNA.
