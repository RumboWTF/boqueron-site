# boqueron.app website
Static site, no build step. Cloudflare Pages auto-deploys on push to main (github.com/RumboWTF/boqueron-site).
- `/`, `/guia`, `/privacy`: public marketing pages for the Boquerón iOS app.
- The `/` page reads the daily expression (read-only) from the app's Supabase, table `daily_expressions`.
- `/yan`: Jan's private Spanish trainer, unlisted, never linked from the main page. index.html = hub, conjugar.html/.js + conjugations.json = conjugation trainer, yan.css = shared styles. sync.js = progress sync to Supabase project "WEB-Boqueron" (account yaaan.tenorio@gmail.com), which is separate from the app's Supabase.

## Rules
- Cache busting: Pages serves stale same-name assets. When a .js, .css or .json changes, bump its `?v=N` in every file that references it (conjugations.json is referenced in conjugar.js, so bump conjugar.js too). Add `?v=1` where there is none yet.
- Trainer language: Spanish with English explanations (not Norwegian).
- Never change anything in the Boquerón app's Supabase project.
- Secret API keys never in client code. Supabase anon/publishable keys are public by design and are used in index.html and sync.js. Planned voice module: Gemini API called through a Cloudflare Worker that holds the key.

## Working with Jan
- Jan is not a coder. After a change, say in two or three plain sentences what changed and why. No code walkthroughs unless asked.
- Short replies. No em-dashes, no filler phrases.
- If you find something else broken, fix it in this task or name it as the next task. Never defer it silently.
- Start each session with `git pull`: Jan works on two machines and sometimes edits on GitHub.
- Commit with clear messages. Ask before `git push` (pushing deploys).
