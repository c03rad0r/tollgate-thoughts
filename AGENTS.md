# AGENTS.md — tollgate-thoughts

Instructions for AI coding agents working in this repository.

`thoughts/*.md` is the source of truth for the site. The GitHub Pages build
(`site/build.py` → `site/public`) is canonical at
<https://c03rad0r.github.io/tollgate-thoughts/>. A NIP-5A nsite mirror is
published from the same `site/public` directory.

## Mirror posts on Brainstorm (Nostr)

Every published post is also mirrored to Nostr as a NIP-23 long-form
article (kind `30023`) so it can be read, searched and discussed on
[Brainstorm](https://brainstorm.world) and in other NIP-23 clients.
Brainstorm is a Web-of-Trust search/read layer over Nostr; there is no
Brainstorm upload API. The mirror is a signed Nostr event on relays.

After adding or editing a post in `thoughts/`:

```sh
python3 scripts/brainstorm_mirror.py --slug <slug>
# or, for every new/changed post:
python3 scripts/brainstorm_mirror.py --all --changed
```

The script:

- reads the frontmatter (`title`, `description`, `date`, `status`);
- publishes a replaceable kind-30023 event with `d=tollgate-thoughts/<slug>`,
  `title`, `summary`, `published_at`, topic `t` tags, the canonical URL as an
  `r` tag, and `imeta` tags for figures;
- backdates `created_at` to the post date (use `--now` to override);
- signs through `NOSTR_BUNKER_URL` (NIP-46) or `NOSTR_SECRET_KEY`;
- publishes to the operator's NIP-65 outbox relays plus
  `wss://tags.brainstorm.world/relay`;
- records the event id, nevent, content hash and relays in
  `.brainstorm-mirror.json`.

Commit the updated `.brainstorm-mirror.json` with the post. A post that has
not changed is skipped; a changed post replaces the same `d` (no duplicate).

### Refresh the nsite

When the site is rebuilt or released, refresh the NIP-5A manifest:

```sh
python3 scripts/brainstorm_nsite.py
```

It runs `site/build.py`, uploads changed files to Blossom
(`https://blossom.primal.net`), and publishes the replaceable kind-35128
manifest with `--identifier thoughts`, keeping the existing nsite address.
The article mirror links to it through an `r` tag.

### Rules

- **Never commit an nsec.** Use the NIP-46 bunker URL or a temporary local
  key supplied at run time.
- **The GitHub Pages URL stays canonical.** The Nostr event is a mirror; do
  not let the note drift from the Markdown.
- **Do not hand-edit the Nostr event.** Change `thoughts/<slug>.md` and
  re-run the mirror.
- **Do not mirror drafts.** A frontmatter `status` beginning with `draft` is
  skipped.
- **Verify before saying it is done:**

  ```sh
  python3 scripts/brainstorm_mirror.py --verify
  ```

  Then open the printed nevent at `https://brainstorm.world/e/<nevent>`.
- **Keep the site build green:** `python3 site/build.py` must pass before
  committing. The Pages workflow builds `site/public` on every push to
  `main`.

## Site editing

- `thoughts/*.md` — the notes. Frontmatter carries the title, description,
  status and date.
- `site/style.css` — the theme. Dark is the default; the toggle swaps the
  accents.
- `site/build.py` — the generator. Pandoc turns Markdown into HTML.
- `site/public/` — generated output; do not edit by hand.

```sh
sudo apt install pandoc        # or your package manager
python3 site/build.py
python3 -m http.server -d site/public 8000
```

Push to `main` to publish the site through GitHub Pages.
