# bluedigitalcorehq.com/beans - setup

Three files. The root is a blank dark page, `/beans/` bounces to Beacons.

## 1. GitHub

Make a **new public repo**. Name does not matter, `bluedigitalcorehq` is fine.

Upload the three files, keeping the folder:

```
CNAME
index.html
beans/index.html
```

Then **Settings > Pages**:

- Source: Deploy from a branch
- Branch: `main`, folder: `/ (root)`
- Custom domain: `bluedigitalcorehq.com`
- Tick **Enforce HTTPS** once it lets you. It stays greyed out until the DNS
  below has propagated, so come back to it after an hour.

## 2. GoDaddy DNS

**Do not change the nameservers. Do not touch the MX records.** The email keeps
working because none of this goes near it.

Delete any existing A record on `@`, then add these four:

| Type | Name | Value | TTL |
|---|---|---|---|
| A | @ | 185.199.108.153 | 1 hour |
| A | @ | 185.199.109.153 | 1 hour |
| A | @ | 185.199.110.153 | 1 hour |
| A | @ | 185.199.111.153 | 1 hour |

And one CNAME:

| Type | Name | Value | TTL |
|---|---|---|---|
| CNAME | www | `<your-github-username>.github.io` | 1 hour |

The dot at the end of the CNAME value is fine either way, GoDaddy adds it.

Optional, for IPv6. Skip it if GoDaddy makes it awkward, nothing breaks without:

| Type | Name | Value |
|---|---|---|
| AAAA | @ | 2606:50c0:8000::153 |
| AAAA | @ | 2606:50c0:8001::153 |
| AAAA | @ | 2606:50c0:8002::153 |
| AAAA | @ | 2606:50c0:8003::153 |

## 3. Wait, then check

DNS takes anywhere from ten minutes to a few hours.

- `bluedigitalcorehq.com` should load a blank dark page
- `bluedigitalcorehq.com/beans` should land on the Beacons product
- Both on `https://`, not just `http://`

If `/beans` shows a GitHub 404, the `beans` folder did not survive the upload.
Upload it as a folder, not as a loose `index.html`.

## The redirect itself

Three fallbacks stacked, because a buyer on a locked-down phone browser should
never hit a dead end:

1. `location.replace` in JavaScript, instant, leaves no back-button trap
2. A `meta refresh` for anyone with JavaScript off
3. A visible link saying "Tap here if nothing happens"

## Changing where it points

If the Beacons URL ever changes, edit `beans/index.html` and replace the URL in
all four places: the canonical tag, the meta refresh, the script, and the link.
EOF
