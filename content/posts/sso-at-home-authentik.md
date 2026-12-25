+++
title = "the login wall in front of thirty apps"
date = "2026-12-25T06:50:00Z"
author = "cleeryy"
authorTwitter = ""
cover = ""
tags = ["homelab", "authentik", "sso", "oidc", "identity", "caddy", "forward-auth", "reverse-proxy", "self-hosted", "authentication"]
keywords = ["authentik homelab", "self-hosted single sign-on", "authentik forward auth caddy", "oidc vs forward auth", "authentik proxy provider", "authentik embedded outpost", "authentik history jens langhammer", "authentik mit license enterprise", "authentik vs keycloak", "authentik vs authelia", "caddy forward_auth copy_headers", "x-authentik-username header", "authentik binding group policy", "authentik cve-2026-25748", "openid connect authorization code flow", "self-hosted identity provider", "authentik caddy forward_auth headers", "single sign-on homelab why"]
description = "One identity provider, thirty applications, seventeen accounts: sixteen apps log in through OpenID Connect themselves, twelve vhosts are gated by a reverse proxy that borrows a login for apps that never learned the protocol. Measured on one homelab: a redirect carrying the scope ak_proxy, a per-app cookie valid 24 hours, a 502 when the gate is gone, and a forged header that walks straight through."
showFullContent = false
readingTime = true
hideComments = false
+++

*The authentik instance in this lab answers for 30 applications as of the morning of 25 December, for 17 accounts spread over family, friends, classmates and colleagues. Sixteen of those applications know how to talk to an identity provider. The other fourteen do not — and they still get a login wall, because the reverse proxy stands in front of them and does the talking.*

*What follows is how those two paths differ on paper, how they converge on the same protocol in practice, and what the wall costs: a measured 502 when the gate is unreachable, a header allow-list that has to be got exactly right, and one more service sitting on the critical path of every protected host.*

## thirty applications, seventeen accounts

The instance is [authentik](https://goauthentik.io/), version 2026.11.0, installed natively in one LXC container (Python, PostgreSQL 17, two systemd units, no Docker inside the container). It has been up since 10 December, 15:58 CET. The discovery document for one of its providers returns 200 on loopback, and the project tagged 2026.11.1 upstream on 17 December.

The inventory is the interesting part. Thirty applications, each with a provider and a group binding. Twenty-eight of them are bound to at least one group — forty bindings in total, counting every group on every application — and two are bound to nothing at all.

| Access group | Applications it opens |
|---|---:|
| `admins` | 19 |
| `friends` | 4 |
| `classmates` | 3 |
| `users` | 3 |
| `infra-admins` | 2 |
| `colleagues` | 2 |
| `developers` | 2 |
| `family` | 2 |
| `security-admins` | 1 |
| `fleett-admins`, `fleett-viewers` | 1 each |
| *(no binding)* | 2 |

Those counts are what SSO buys in a lab with more people in it than the administrator. `admins` covers the plumbing: Proxmox, the backup server, Grafana, the DNS console, the \*arr applications, the dashboard. `friends` and `family` reach the photo library, the password manager and the file drop; `classmates` reach the SSH bastion and the wiki. Removing a person from the lab is a group edit, not a password rotation across five applications. That is the honest argument for an identity provider at home, and it is about people rather than about convenience.

Two applications carry no binding: `affine` (left open on purpose, so that any authenticated account can open it) and `tatooine-tp`, the lab's Kubernetes teaching vhost. An application with no binding is not closed — authentik treats an unbound application as available to everyone who can authenticate. I knew about the first one. The second one I only confirmed while checking this table, which says something about how the control is maintained: a missing binding looks identical to a correct one until you read it.

The other breakdown matters more for the rest of this piece. Fourteen of the thirty applications use a **proxy provider**; sixteen use an ordinary OAuth2/OpenID Connect provider. Set out in two lists:

- **Native OIDC login (16):** Nextcloud, Immich, Forgejo, Grafana, Proxmox VE, Proxmox Backup Server, Vaultwarden, NetBird, Warpgate, Open WebUI, Infisical, and a handful of smaller internal tools.
- **Behind a proxy gate (14):** the code forge's IDE (code-server), the Guacamole remote desktop, the homelab wiki, the dashboard, the OpenCode server, the \*arr applications, qBittorrent, FlareSolverr, `tasks`, `tatooine-tp`.

Sixteen applications can hold a conversation about tokens. Fourteen cannot say the word "token", and they are the ones that need the wall most.

## what authentik is, and the line inside it

authentik was started as a personal project by Jens Langhammer in Hamburg. The project's own [birthday retrospective](https://goauthentik.io/blog/2023-11-1-happy-birthday-to-us/) dates the first commit to 11 November 2018; the GitHub repository was created on 30 December 2019 (the API's `created_at` says so). It got attention in the self-hosting community around 2021, and in April 2022 Open Core Ventures approached the author. [Authentik Security was founded in November 2022](https://goauthentik.io/blog/2023-11-1-happy-birthday-to-us/), as in its own words "a public benefit company building on top of the open source authentik project"; [CB Insights](https://www.cbinsights.com/company/authentik) records $2M raised in that period.

The licence is where you need to look twice. The repository's `LICENSE` puts everything under MIT **except** one directory: `authentik/enterprise/` carries its own "authentik Enterprise Edition (EE) license", which permits production use only with a subscription. Both live in the same tree, and the enterprise features are switched on by installing a licence key into the ordinary build — the docs describe it as the same images and the same upgrade path. GitHub's own classifier gives up and reports `NOASSERTION`. For a homelab the practical consequence is small (the open-source part covers OIDC, SAML, LDAP, RADIUS, SCIM and the proxy provider), but anyone adding the project to a company needs to know the boundary is a directory, not a separate product.

The architecture is a split by language. The core is Python and Django with PostgreSQL; the parts that touch requests on the wire are separate Go binaries called **outposts**. The embedded outpost in this lab is a proxy-type outpost serving fourteen providers; it is the single process that answers when Caddy asks "is this user allowed".

For scale, this is the lightweight contender rather than the incumbent. Keycloak, Red Hat's Java server, had its first production release in [September 2014](https://en.wikipedia.org/wiki/Keycloak), was donated to the CNCF in April 2023 and is an incubating project there — 38,734 GitHub stars against authentik's 26,775, measured on 25 December. Authelia went the other way round: it began in 2016 as a two-factor portal for nginx by Clément Michaud, was rewritten in Go for version 4 in 2019, and grew its OpenID Connect *provider* only with [v4.29 in May 2021](https://github.com/authelia/authelia/releases/tag/v4.29.0), where the release notes called it a beta. If your need is "a gate in front of a proxy" and nothing more, Authelia is the smaller tool. If your need is "the same service that gates the reverse proxy also speaks OIDC to Nextcloud", authentik is the one that already has both, which is why this lab runs it.

Version numbers follow the calendar, year then month: the instance is on 2026.11.0, upstream tagged 2026.11.1 on 17 December, and my notes from late October record 2026.8.3. Three minor versions have gone by since then — that is the upkeep to budget for, not the install.

## a login is delegated, a request is not

OpenID Connect is [an identity layer on top of OAuth 2.0](https://openid.net/specs/openid-connect-core-1_0.html) — the spec's own abstract says "simple identity layer". The important word is *delegated*. When an application offers "log in with authentik", it sends the browser to the identity provider's authorization endpoint with its own client identifier, a redirect URI and a list of scopes; the user authenticates at the provider, once; the provider sends a short-lived authorization code back to the application, which exchanges it server-side for tokens that include claims — preferred username, e-mail, name, group list. The application then decides whether to accept you and opens **its own session**, in its own cookie.

That last clause explains why SSO is less seamless than it sounds. One identity provider session, N application sessions. The provider authenticates more rarely than the applications redirect. authentik's own event table shows the shape in the last thirty days: `authorize_application` 158 times, `login` 46 times, spread over three accounts (44 of those logins by the admin one). Three and a half application authorizations per login is the visible part of delegation.

Sixteen applications in this lab can run those steps themselves. The other fourteen cannot, and that includes software that is simply too old to care: qBittorrent's web UI, the \*arr family, a Go remote desktop gateway, a wiki, a small Go dashboard. The classic answer for them is a jail of trust added at the proxy: authenticate the user elsewhere and let the application believe what it is told. That is what forward auth is, and Caddy implements it as an opinionated wrapper around its reverse proxy.

## the proxy that borrows a login

Caddy's documentation is short, and the two lines that matter are these: `forward_auth` "proxies a clone of the request to an authentication gateway". If the gateway answers any 2xx, "access is granted and the header fields in `copy_headers` are copied to the original request"; otherwise, "the upstream's response is copied back to the client" — typically a redirect to the login page. The directive is literally a `reverse_proxy` with the method forced to `GET`, the URI rewritten, and the two headers `X-Forwarded-Method` and `X-Forwarded-Uri` added.

Here is the actual block, from this lab's Caddy configuration, with the hostnames replaced:

```caddy
@app.example.com host app.example.com
handle @app.example.com {
	forward_auth authentik:9000 {
		uri /outpost.goauthentik.io/auth/caddy
		copy_headers X-Authentik-Username X-Authentik-Groups X-Authentik-Email X-Authentik-Name X-Authentik-Uid
	}

	reverse_proxy app:8080
}
```

The URI is authentik's own integration endpoint; the names on `copy_headers` are the identity headers the outpost emits. On this lab, twelve vhosts in the Caddy repository carry a block like that one (six public hosts, six internal ones), and two of the fourteen proxy providers are not referenced by any gate in that repository — an inconsistency I found in the count, not something that broke.

What does the gate actually ask the outpost? A browser that has never seen the application gets a `302` and a `Location` header. Truncated and with identifiers masked, one looks like this:

```
https://authentik.example.com/application/o/authorize/
  ?client_id=<masked>
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Foutpost.goauthentik.io%2Fcallback
       %3FX-authentik-auth-callback%3Dtrue
  &response_type=code
  &scope=profile+openid+email+entitlements+ak_proxy
  &state=<masked>
```

The shape of that URL is the point: a browser hitting a protected vhost is being sent through an **OAuth 2.0 authorization-code request**, executed by the outpost on behalf of an application that does not know the protocol. The giveaway is the scope `ak_proxy`, added by authentik, alongside the ordinary `openid profile email`. When the browser comes back with a code, the outpost sets a cookie and Caddy retries the original request with the identity headers attached.

The code confirms it as much as the wire does. In the version installed here, the proxy provider type inherits from the OAuth2 provider type — a Python `__mro__` dump runs `ProxyProvider`, `OutpostModel`, `OAuth2Provider`, `Provider` — so a forward-auth application is an OAuth2 client with an extra mode. The documentation says as much in plainer words: for the proxy provider, authentik "uses OAuth2 behavior configured on the proxy provider".

The session that comes out of it is per application. The cookie the outpost sets is named `authentik_proxy_<hash>` — three protected hosts probed today returned three different hashes, so it is one cookie per provider rather than one shared across the lab — and it arrives with `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/` and `Max-Age=86401`. That last number matches the provider's access-token validity of 24 hours, plus one second. So "logged in through SSO" concretely means: one identity at the provider, and a separate 24-hour pass issued to each host. Two consequences follow without any further measurement. Changing who is in a group changes the *next* authorization, not the pass already handed out. And a host that has never been given a cookie redirects to the provider even if the provider would authenticate the person instantly.

The bundle of headers is the application's whole idea of who you are. authentik's documentation lists them: `X-authentik-username`, `X-authentik-groups` (pipe-separated), `X-authentik-email`, `X-authentik-name`, `X-authentik-uid` (a hash), plus entitlements and a few `X-authentik-meta-*` markers. Nothing signs them. They are trustworthy only because the application is not reachable except through the proxy that adds them.

## an afternoon with four hostnames

That assumption — the header is only believable because the proxy wrote it — is worth testing rather than asserting. Docker is available on this host, so I built a bench out of two containers: a small Python stub that pretends to be the auth gateway (returning 200 plus headers on `/auth`, a 302 on `/deny`) and also acts as the application, echoing back the headers it receives; and Caddy 2.11.7 in front, with four vhosts, all on loopback with plain HTTP.

The results of one request each:

| vhost | gate | response | what reached the app |
|---|---|---|---|
| `direct` | none | 200, 3.9 ms | no identity headers |
| `granted` | 200 + headers | 200, 6.4 ms | `X-Authentik-Username: labuser`, `X-Authentik-Groups: admins\|family` |
| `denied` | 302 | 302 to the login page, 4.2 ms | the request stopped there |
| `nobodyhome` | nothing listening | **502**, 3.8 ms | — |

Two of those rows are the whole contract. On `granted`, the application never saw a token, a cookie or a redirect — only the two header values the proxy copied, plus an `X-Forwarded-For`. On `nobodyhome`, with nothing listening on the gateway's port, Caddy answered 502 itself: the gate is not a background check, it is on the request path. In production those two roles — reverse proxy and identity provider — sit on different Proxmox nodes here (Caddy on `pve1`, authentik on `pve3`), so a protected vhost on one node is only as available as the other. An unreachable gateway that drops packets instead of refusing would look worse than this test: a refused connection fails in 3.8 ms, a timeout is paid on every request until the proxy gives up. The bench was one request per case on loopback with no TLS, which is enough to establish the ordering, not enough to quote as production latency.

The bench also found something I would not have asserted out loud. With the `granted` vhost passing, I sent two extra headers from the client: `X-Authentik-Username: forged` and `X-Authentik-Email: attacker@example.org`. The username in `copy_headers` was overwritten by the gateway's value. The e-mail was not in `copy_headers`, so it arrived untouched at the application:

```
"X-Authentik-Email": "attacker@example.org",
"X-Authentik-Groups": "admins|family",
"X-Authentik-Username": "labuser"
```

The list on the `copy_headers` line is not a filter, it is an allow-list of values the proxy vouches for. Anything a client puts in a header that the application happens to trust, and that the proxy did not overwrite, gets through. Which means the security question is never "is it behind SSO?" but "which headers does this application read, and are all of them on the list?" — the same point Authentik's own advisory makes from the other direction.

## what the wall has already broken

Four failures and one trap, collected from this lab's own notes rather than imagined.

**An application without a binding is open to everyone authenticated.** Not "closed until configured" — open. The binding is the control; the provider and the application entry are plumbing. On this instance 28 applications have one and 2 do not, and the `guests` group exists and is bound to nothing. An account in `guests` can authenticate at the provider and will then be admitted to anything unbound.

**A proxy application is an OAuth2 client, so it inherits the OAuth2 machine-to-machine problem.** When NetBird's SSO was wired up, its embedded Dex could not read authentik's discovery document: Cloudflare's Bot Fight Mode answered the Go HTTP client with a `403` and a `cf-mitigated: challenge` header, while a browser passed. The symptom appeared on the wrong end, in `netbird-server`'s logs about a failed connector. The fix required an IP access rule on the zone, which is evaluated before bot mode — on the free plan a WAF skip rule is not an option. Nothing about that is authentik's fault; it is the price of putting the identity provider on a CDN that also does bot fighting.

**Native mobile clients do not follow a login redirect.** On the OpenCode vhost, the iOS application connects to the API with HTTP Basic. Behind `forward_auth` it received a 302 and reported `Couldn't Pair - The server returned HTTP 302` (this is noted in the configuration from 30 November 2026). The vhost now routes a request that already carries the right `Authorization` header straight to the upstream, before the gate. It works, and it is a hole by design: that hostname now has a second way in, guarded by one secret rather than by the identity provider.

**A vhost gate covers the APIs too, including the ones that were meant to be called anonymously.** The dashboard host has been entirely behind the `admins` binding since late November, widget API paths included; the same applies to FlareSolverr, while Prowlarr talks to it over an internal hostname instead. The reverse of that pattern is Infisical: its provider exists, its vhost carries no gate, and the comment in the Caddy file explains why — its CLI uses its own API authentication, and a `forward_auth` would answer the CLI's login POST with a redirect.

**Forward auth itself had an authentication bypass.** CVE-2026-25748 ([GHSA-fj56-5763-j8pp](https://docs.goauthentik.io/security/advisories/GHSA-fj56-5763-j8pp)): a malformed session cookie made the proxy provider's forward authentication fail *open* behind Traefik or Caddy — no `X-Authentik-*` headers were set, and depending on whether the application requires such a header, an attacker could get in. The advisory is unusually blunt about the workaround: "There are no workarounds", and if you cannot upgrade, deactivate the reverse-proxy entries for forward-auth applications. Fixed in 2025.10.4 and 2025.12.4; this lab's 2026.11.0 is past both.

And one more that is not a failure, just a boundary that is easy to misread. On this host, the upstreams answered directly on their own addresses — a probe from my own container reached the code-server port in 29 ms and the Guacamole port in 6 ms, no proxy involved. The gate is a gate for traffic that chooses to use it. The Caddyfile in this lab says so about the internal zone: "a routing namespace, not an access-control boundary." Same sentence applies to the identity headers: they are only a control if the network does not hand you a shortcut.

## so is an identity provider worth it at home?

For one person with two services and nothing published to the internet, no. A password manager and a reverse proxy that asks for a password would connect fewer pieces and never return a 502 because the login service rebooted. The discomfort of SSO at home is genuine: it adds a service whose unavailability takes the lab down with it, and it adds a policy surface — thirty applications and forty group bindings — that has to be maintained.

It starts paying, in my experience with this setup, when three things are true at once: there are several humans, at least one service is reachable from outside the house, and you have had to take someone's access away. That last one is the real economics. Without a directory, offboarding a friend means remembering which of a dozen services has an account for them. With one, it is a group membership — with the caveat measured above: the *next* authorization. The 24-hour cookie already issued keeps working until it expires.

If you are wiring this up, five checks are worth more than a screenshot of the login page:

1. **Anonymous request.** `curl` a protected hostname with no cookies. You want a 302 to the provider's authorize endpoint, not a 200 and not a 404. On public hosts behind a bot challenge, the first 302 you meet may be that challenge, not the identity provider — pass it before you judge the gate.
2. **Read the binding, not the green tick.** For every application, list its bindings and groups: an unbound application is open to every account, and the UI does not shout about it. Check whether the group you think guards it actually does.
3. **Test with a user outside the group.** Passing authentication is not passing authorization. A member of an unrelated group should be refused, and a member of the bound group admitted; that is a thing you can prove by logging in as each.
4. **Try the upstream behind the proxy's back.** From another network segment, from inside the container host, from a phone on the guest Wi-Fi. If the application answers without the proxy, its identity headers are decoration.
5. **Find out what the lab looks like without the provider.** Not at 2 a.m. during an upgrade, but in a window you chose: stop the identity provider, then count which applications still answer. Every forward-auth vhost will return 502; native OIDC apps keep their existing sessions and quietly stop accepting new logins. That list is the blast radius, and it is the number to remember when you decide what to snapshot before touching the IdP.

The last practical rule I follow is to keep a native login path for the tools that can lock you out of your own infrastructure: the backup server keeps its own realm alongside the authentik one, and the password manager was configured to keep accepting its own password login alongside SSO — because a password manager that only accepts SSO from an identity provider you cannot reach is a vault with the key inside. Everywhere else, the wall does its job: 30 applications, 17 accounts, one place where a name is a member of a group, and one more service to back up.
