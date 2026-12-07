---
title: Sign in with Frely
description: How an app signs its users in with Frely (OIDC authorization code with PKCE), reads the user's Teams, and receives webhooks when a pack starts or ends.
applies_to: any
updated: 2026-12-07
order: 8
---

# Sign in with Frely

## What does an app get from Sign in with Frely?
<!-- id: sign-in-with-frely-overview -->

An app uses Frely as its login, its Team list and its payment. The app registers once in the Creator Console. A user signs in on a Frely page, approves the app, and the app receives the user's identity. Points are optional: an app can use login and Teams only.

Scopes the app can ask for:

| Scope | Result |
| --- | --- |
| `openid` | A stable user ID in `sub`. |
| `email` | The user's email address and whether it is verified. |
| `profile` | The user's display name. |
| `team:read` | A `teams` claim with the Teams the app's owner owns and the user belongs to. |
| `points:use` | The Apps API calls for holding and committing points (see [Charging for a website with points](./website-points.md)). |

## Which domains can an app use?
<!-- id: sign-in-with-frely-domains -->

Registering an app needs the `website.publish` capability. It comes with a plan, and an operator can resell it to its own customers through a plan like any other capability. No other grant is needed.

An app can sit on:

- A host one level below the platform's own domain, such as `shop.frely.cloud`. It works at once.
- A domain the owner controls. The app is saved unpublished with its sign-in switched off. The console shows a DNS TXT record, `_frely-verify.<host>` with the value `frely-site-verification=<token>`. Add the record, then press Verify domain. A match publishes the app and switches sign-in on. Changing the host starts the check again.

A host the platform serves itself, or one another app already uses, is refused (`app_domain_reserved`, `app_domain_taken`). An app that is not verified answers `app_domain_unverified` with the record to add.

## How does the app sign a user in?
<!-- id: sign-in-with-frely-flow -->

Prerequisites: a registered app with its client ID, client secret and at least one redirect URI on the app's own host. The discovery document is at `https://frely.cloud/.well-known/openid-configuration`.

1. Send the browser to the `authorization_endpoint` from the discovery document with `response_type=code`, `client_id`, `redirect_uri`, `scope=openid email profile`, a random `state`, and a PKCE `code_challenge` with `code_challenge_method=S256`.
2. The user signs in to Frely and approves the app.
3. Frely redirects to the `redirect_uri` with `code` and `state`. Check that `state` matches.
4. The app's backend exchanges the code at the `token_endpoint` with its client ID and secret, the `redirect_uri` and the PKCE `code_verifier`.
5. The app reads the user at the `userinfo_endpoint` with the access token.

| Error | Cause | Fix |
| --- | --- | --- |
| `invalid_redirect_uri` | The redirect URI is not registered for the app. | Add it in the Creator Console. |
| `invalid_grant` | The code expired, was used, or the PKCE verifier does not match. | Start the sign-in again. |

## How does the app read the user's Teams?
<!-- id: sign-in-with-frely-teams -->

With the `team:read` scope, the userinfo answer holds `teams`: a list of `{id, name, role, roles}` for the Teams the app's owner owns and the user belongs to. `role` is `owner` for the Team's owner, otherwise the user's first role in the Team, and `roles` lists them all. Teams owned by anyone else are never listed. Teams are read-only in this version: an app cannot create Teams or change members.

## How does the app learn that a pack started or ended?
<!-- id: sign-in-with-frely-webhooks -->

The owner sets a webhook URL on the app, on the app's own host, in the Creator Console. Frely shows the webhook secret once. Frely sends a `POST` with a JSON body `{id, type, created, data}` for two event types:

- `pack.purchased`: a buyer's pack that includes the app became active.
- `pack.ended`: the pack ended or expired.

`data` holds `sub` (the user ID), `planId`, `subscriptionId`, `effectiveStart` and `effectiveEnd`. Each request carries the headers `Frely-Event-Id` and `Frely-Signature: t=<unix seconds>,v1=<hex>`. To verify, compute HMAC-SHA256 of `<t>.<raw body>` with the secret, compare it to `v1`, and reject a `t` that is not recent. Answer with any 2xx status. Frely retries other answers with a growing delay, then stops. Handle repeated events by `id`.

Events cover packs bought after the webhook URL was first set.

## How does an app test without real payments?
<!-- id: sign-in-with-frely-test-mode -->

The owner turns on test mode for an app in the Creator Console. Frely creates a second client whose ID starts with `site_test_`, with its own secret shown once. In the Plan form, the owner marks a pack as a test pack. A test pack must cost nothing.

The test client sees and buys only test packs, and the live client sees only live packs. A test token does not work for the live client, and the other way round. Points held with a test token come only from test packs. Webhook bodies carry `livemode: false` for test packs and `livemode: true` for live ones.
