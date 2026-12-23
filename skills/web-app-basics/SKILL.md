---
name: web-app-basics
description: Use when building or changing anything that runs on the web and has users, logins, accounts, forms, comments, uploads, payments, an API or a database, including web apps, multiplayer game servers, bots with a web dashboard and sites built on Supabase, Firebase or similar backends. Not needed for a static site with no logins and no forms.
---

# Web app basics

Once other people can log in to or type into what the user built, mistakes become other people's problem too. These are the most common holes in AI-written web apps, worst first. Apply them while writing the code, not as a clean-up afterwards.

## Ground rules
- Explain and ask before anything risky. Never handle credentials. Stop on surprises.
- Prefer what the framework already does over writing it yourself. Most of this is built in and switched on by default. The usual way to break it is an escape hatch.
- When you write code that touches a rule below, tell the user in one plain sentence what you did and why.

## 1. User input is never code (XSS and injection)
*Why:* if text a user typed ends up running as code in someone else's browser (cross-site scripting, XSS) or in the database (SQL injection), the attacker can act as that person or read the data. Both are in the OWASP Top 10.
- Let the framework insert text into pages. React, Vue, Svelte, Angular and most template engines escape it automatically.
- **Avoid the escape hatches** with anything a user could have influenced: `innerHTML`, `outerHTML`, `document.write`, `dangerouslySetInnerHTML`, `v-html`, `{@html}`, `|safe`, `{!! !!}`, `eval`, `new Function`. If HTML from users is really needed (for example rendered Markdown), clean it with a maintained sanitiser library first, and tell the user.
- **Databases:** use the query builder, ORM or parameterised queries. Never build a query by gluing user input into a string.
- User-supplied links: allow only `http:` and `https:`, so `javascript:` links can't run code.

## 2. Check who's allowed, on the server, every time
*Why:* the most common serious flaw in web apps is users reaching data that isn't theirs, simply by changing an ID in a request (OWASP: Broken Access Control).
- Every action that reads or changes data checks on the **server** that the logged-in user may do it to **that** record. Hiding a button in the page isn't protection.
- **Don't build your own login or password storage.** Use the framework's authentication or a hosted login service. Never store passwords yourself in plain text or with home-made hashing.
- **Payments:** use the payment provider's hosted checkout page, so card details never pass through the user's server.

## 3. The browser is public
*Why:* everything sent to the browser can be read by anyone, including keys hidden in the JavaScript.
- No secret keys in frontend code. Only keys the provider calls *public*, *publishable* or *anon* may go there.
- Watch for environment variables that are copied into the browser bundle by name, for example `NEXT_PUBLIC_…`, `VITE_…`, `REACT_APP_…`, `EXPO_PUBLIC_…`. A secret in one of those is published.
- Error messages shown to users say what went wrong, not the stack trace, query or file paths.

## 4. If the browser talks to the database directly, lock the database
*Why:* with Supabase, Firebase and similar services, the browser holds a public key and talks to the database itself. The only thing stopping anyone with that key from reading or changing every table is the database's access rules. Leaving them off is a well-documented way AI-built apps leak user data.
- Supabase: Row Level Security on for **every** table, with policies that limit each user to their own rows. Firebase: Security Rules that aren't "allow all" or "test mode".
- The admin key (Supabase *service role*, Firebase *Admin SDK*) is server-side only. See `secrets-handling`.
- **Test it:** try reading and writing another user's data while logged out and while logged in as a different test user. Both should fail.

## 5. Actions on the user's behalf (CSRF)
*Why:* another website can try to send a request to the app using the visitor's logged-in session (cross-site request forgery, CSRF). Modern browsers block much of this by default; the framework handles the rest if you let it.
- Keep the framework's CSRF protection on. Don't switch it off to make a form or an API call work. Find out why it's failing instead.
- Changes (create, update, delete, pay) never happen on a plain `GET` link.
- Login cookies: `HttpOnly`, `Secure`, and `SameSite=Lax` or `Strict`.

## 6. Don't let other sites frame the app (clickjacking)
*Why:* another website can load the app in an invisible frame and trick a logged-in visitor into clicking a real button ("Delete account") hidden behind a fake one ("Claim prize"). One response header stops it.
- Send `Content-Security-Policy: frame-ancestors 'self'` (or `'none'`), set in the framework's middleware or the hosting platform's headers file. The older `X-Frame-Options: DENY` does the same and can be sent alongside.
- A `<meta>` tag can't set this; it must be a real response header. Static hosts that don't allow custom headers can't set it, which is acceptable for sites with no logins.
- Serve the app over HTTPS only.

## 7. Check before calling it done
- Search the code for the escape hatches in section 1 and for secrets in frontend code (section 3). Explain any you find.
- After deploying, check the headers, for example `curl -sI https://<site> | grep -iE "content-security-policy|x-frame-options"`.
- Run the database test in section 4.
- If scanners are installed, `semgrep scan --config p/default --metrics=off <folder>` catches many of these patterns. See `safe-code-intake`.

## Stop and ask if
- a secret key is, or is about to be, in frontend code or a `…PUBLIC…` variable
- a database table is reachable from the browser without access rules
- the user wants to build their own login, password storage, encryption or card handling
- making something work seems to require turning off CSRF protection, escaping or access rules

## Report
Follow "How to report" in `AGENTS.md`: the answer first, then why, what you recommend, what you haven't checked, one question if you need a decision, and technical details last. Start with whether it's ready for real users. For each problem, say what a stranger could do with it, for example "anyone who is signed in can read other customers' invoices".

The technical details cover, when they apply: user input run as code, server-side access checks, secrets in the frontend, database access rules, CSRF and cookies, and the framing header.

> ❓ **Expert input needed:** whether a full Content-Security-Policy belongs in a beginner skill; which hosting platforms to give header examples for.
