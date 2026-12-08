# dd.support — Digital Doughnuts website

Source for [www.dd.support](https://www.dd.support), built with
[MkDocs](https://www.mkdocs.org) + [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
and hosted on GitHub Pages.

## Local preview

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve    # http://127.0.0.1:8000
```

## Deploy

The site is published with MkDocs' built-in deploy command, which builds the site and
pushes it to the `gh-pages` branch:

```bash
mkdocs gh-deploy
```

In the GitHub repo, set **Settings → Pages → Source: Deploy from a branch**, branch
`gh-pages`, folder `/ (root)`. Commit your source changes to `main` separately as usual;
`gh-deploy` only touches the `gh-pages` branch.

## Custom domain (www.dd.support)

`docs/CNAME` contains `www.dd.support`. At your DNS provider:

| Type  | Name | Value |
|-------|------|-------|
| CNAME | www  | `<your-github-username>.github.io` |
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |

Then in **Settings → Pages**, set the custom domain and tick **Enforce HTTPS**.
