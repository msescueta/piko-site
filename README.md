# piko-site

Public support and privacy pages for **PIKO – The Pinoy Game**, served by GitHub Pages:

- Support: https://msescueta.github.io/piko-site/
- Privacy Policy: https://msescueta.github.io/piko-site/privacy/

The privacy policy source is `docs/privacy-policy.md` in the (private) app repo.
To update: copy it to `privacy-policy.md` here, run `python3 build.py`, commit and push.

## Announcements (news in the app, no new build needed)

PIKO 1.0.3+ reads `announcement.json` from this site when it opens (at most once
an hour). Edit it, commit and push; GitHub Pages publishes it in about a minute.

No announcement:

```json
{ "announcement": null }
```

A new version is out (shown only to players on an older version, with an
**Update** button that opens the App Store / Google Play):

```json
{
  "announcement": {
    "id": "v1.0.4",
    "title": "PIKO 1.0.4 is here! 🎉",
    "message": "New streets and smoother hops. Update now to play!",
    "olderThan": "1.0.4"
  }
}
```

General news, also sent as a phone notification at a set time:

```json
{
  "announcement": {
    "id": "fiesta-2026-12",
    "title": "Fiesta week on PIKO! 🎊",
    "message": "Hop through the fiesta streets and beat your best score!",
    "startsAt": "2026-12-05T19:00:00+08:00",
    "endsAt": "2026-12-12T23:59:00+08:00"
  }
}
```

| Field | Required | What it does |
|---|---|---|
| `id` | yes | Unique name. Each id is shown **once** per phone — use a new id for new news. |
| `title` | yes | Up to 80 characters. |
| `message` | yes | Up to 400 characters. |
| `startsAt` | no | Not shown before this time. If it's still in the future when a player opens PIKO, they also get a **phone notification** at that time (if they allowed notifications and Reminders is on). Without it, the news only shows as a card the next time they open PIKO. |
| `endsAt` | no | Not shown after this time. |
| `olderThan` | no | Only for app versions older than this (e.g. `"1.0.4"`), and adds an **Update** button to the store. |
| `platforms` | no | `["ios"]` or `["android"]` to target one platform. |
| `link` | no | Custom button: `{ "label": "Read more", "url": "https://…" }` (https only). |

Tips: times use ISO format with the Philippine offset (`+08:00`). Players only
get news after opening PIKO at least once while it's posted, so post a few days
before `startsAt`. If the JSON is broken, the app simply ignores it — check it at
https://jsonlint.com before pushing.
