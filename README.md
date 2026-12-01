# People Are Wild — Companion App (Prototype)

An interactive companion to *People Are Wild: A Field Guide to Understanding Human Behavior* by Stacy McCoy, LCPC (Root & Crown Books).

The app is a single, self-contained web page (`index.html`). It runs in any modern browser on phone or desktop, with no build step and no server.

## What's inside

- **Mapping the Wild**: the book's five landmarks and their zones, each linked to its chapters
- **Five encounters**, one per landmark, each structured around the PAW method (Pause, Assess, Witness) and ending with Field Guide Prompts
- **The Ensemble**: five interconnected characters and a relationship map
- **Book Owner Access**: expanded chapter content (key ideas, chapter PAW steps, Field Guide Insights, prompts)
- **Notes from the Field**: private reflections, stored only in the reader's browser
- **Internal Campsite**: grounding tools from Chapters 6, 10 and 11

## Run it

Open `index.html` in a browser.

To publish it online with GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, then save. The app will be live at `https://2introspect-sudo.github.io/PAW-App/`.

## Prototype notes

- Characters, their backstories and the four new encounter stories are placeholder drafts.
- Chapter 2 is placed at Trigger Canyon and Chapter 6 at Inner Compass Clearing as draft mappings, pending confirmation in the manuscript.
- Book-owner content is encrypted in the page (AES-256-GCM, with the key derived from the reader's answer to the Chapter 8 question using PBKDF2-SHA256). It is unlocked on the reader's device; the answer is not stored in this repository.
- Character art is cropped from the concept mockup and is not final.

This app is an educational companion to the book. It is not therapy or a substitute for care from a licensed professional. If you are in crisis in the U.S., call or text 988.

© 2026 Stacy McCoy. All rights reserved.
