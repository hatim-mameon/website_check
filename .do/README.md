# Deployment

This repo serves **two brands from one DigitalOcean App Platform app**.

| Hostname | Branch | Component |
|---|---|---|
| `mameon.com`, `www.mameon.com` | `mameon` | `website-check` |
| `www.aengus.ai` | `main` | `aengus-site` |
| `clownfish-app-knouw.ondigitalocean.app` | `mameon` | `website-check` (catch-all) |

App ID `769f144a-8db7-4ac3-a67b-ef36608c1cdb`, region `lon`.

Routing is by request hostname (`ingress.rules[].match.authority`), so both
brands share one app, one set of domains and one set of certificates. The
`mameon` branch is `main` plus a rebrand commit; `main` is the Aengus site.

## Branches

- **`main`** — the Aengus site. Serves `www.aengus.ai`.
- **`mameon`** — the mameon site. Serves `mameon.com`. It is `main` plus the
  rebrand commit, so changes shared by both brands land on `main` first and
  then merge into `mameon`.

## Deploying: auto-deploy is currently OFF

Both components use a plain `git:` clone source, which does not support
`deploy_on_push`. **Pushing does not deploy.** Trigger a build by hand:

```sh
doctl apps create-deployment 769f144a-8db7-4ac3-a67b-ef36608c1cdb
```

That rebuilds both components from their branch tips. Check it landed:

```sh
doctl apps list-deployments 769f144a-8db7-4ac3-a67b-ef36608c1cdb | head -3
curl -s https://www.mameon.com/ | grep -o '<title>[^<]*'   # expect: mameon
curl -s https://www.aengus.ai/  | grep -o '<title>[^<]*'   # expect: Aengus
```

Check the hostname, not the deployment status: a green deploy with the wrong
branch routed to the wrong host still looks green.

### Why it is off, and how to restore it

Components were converted from `github:` bindings to `git:` sources because DO
rejects branch changes on the github binding for this account
(`GitHub user not authenticated`). Adding components and no-op updates work;
only the branch change fails. To restore auto-deploy, re-authorize the DO
GitHub App as the account owning the API token, then convert both components
back to `github:` sources with `deploy_on_push: true`.

## Changing the spec

`.do/app.yaml` is an exact export of the deployed spec and **DigitalOcean never
reads it**. Nothing there takes effect until applied:

```sh
doctl apps propose --app 769f144a-8db7-4ac3-a67b-ef36608c1cdb --spec .do/app.yaml  # validate only
doctl apps update  769f144a-8db7-4ac3-a67b-ef36608c1cdb --spec .do/app.yaml
doctl apps spec get 769f144a-8db7-4ac3-a67b-ef36608c1cdb > .do/app.yaml            # re-export after
```

`apps update --spec` **replaces the whole spec**. Anything the file omits is
deleted — including `domains:`, which would detach all three hostnames. Always
`propose` first, and re-export afterwards so this file never drifts.

`.do/proposed-redirects.yaml` holds 17 redirect rules that have never been
deployed. See the header in that file before adopting any of them.

## Not managed here

- `app.mameon.com` is the product, a different app. Every CTA on **both** sites
  points at it, aengus.ai included.
- The `aengus.ai` apex is **not attached** to this app — only `www.aengus.ai`.
  Something outside DigitalOcean 301s the apex to `www`; it has not been
  identified. If apex Aengus traffic ever breaks, start there.
