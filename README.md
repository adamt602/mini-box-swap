# Mini Box Swap

A static page for local Pokémon mini box toy trades, published with GitHub Pages.

Trade offers are sent to the configured Formspree form. They are not stored in this public repository.
The Formspree endpoint is public by design; no API key is needed in the site.

Edit the `CONFIG` and `TOYS` blocks in `index.html` to change the area, toy checklist and duplicates.
Commit and push to `main` to update GitHub Pages. To change where submissions go, update both the
form `action` and `CONFIG.FORMSPREE_ENDPOINT`.

Form submissions can be viewed in your Formspree dashboard. Email delivery depends on that form's
notification settings. Browser checks use intercepted requests and do not send sample offers.

Toy photos are stored locally in `assets/toys/` and shared by the hero and checklist.
Source links and attribution are recorded in `assets/toys/SOURCES.md`.
