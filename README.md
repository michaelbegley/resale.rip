# resale.rip

The one-page site for RIP RESALE: the logo, a light/dark switch and an email sign-up.

- **The page** is `index.html`. Everything is in that one file.
- **Sign-ups** go to Kit (kit.com), not to this repo.
- **Counting:** GoatCounter counts visits and each sign-up (as an event named `resale.rip/signup`). It uses no cookies, and the email address is never sent to it. Cloudflare Web Analytics counts visits too.
- **If you change anything inside a `<script>` in `index.html`,** the matching `sha256-...` value in the page's Content-Security-Policy line has to be recomputed, or that script stops running.
- **Hosting** is GitHub Pages from the `main` branch. The `CNAME` file holds the custom domain.
- **To change the page**, edit `index.html` on GitHub (pencil icon) and commit. It goes live in about a minute.
- The footer's Instagram icon is from Phosphor Icons (MIT licence, see `LICENSE-phosphor.txt`).
