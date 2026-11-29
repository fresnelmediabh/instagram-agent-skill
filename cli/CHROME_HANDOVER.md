# Handover for Claude in Chrome: Meta app + Instagram token

Paste everything below the line into Claude in Chrome (desktop Chrome).

---

## Goal
Get an Instagram access token for the account **@fresnelmedia** so a command line tool can read its posts/insights, manage comments and publish. We use Meta's **official "Instagram API with Instagram Login"**. No scraping, no unofficial APIs.

## Who is who
- The user is logged in (or will log in) to developers.facebook.com themselves.
- You drive the browser. The user approves anything sensitive.
- @fresnelmedia is already a **Professional** Instagram account (confirmed).

## Hard rules
1. **Never ask for, type, or store a password, 2FA code, or ID document.** If a login, 2FA, captcha or identity check appears, STOP and tell the user to do it themselves, then continue.
2. **Never post, comment, DM, follow or change anything on the Instagram account.** This task only creates a developer app and a token.
3. **Do not read the token aloud, screenshot it, or paste it into chat.** When the token is displayed, tell the user "the token is on screen, copy it yourself" and let them copy it. They will paste it into their own terminal.
4. If a step asks for a payment method, business verification, or app review, STOP and ask. None should be needed for development mode.
5. Meta's UI changes often. If a label differs from below, use judgement, but if you are unsure what a button does, ask the user instead of guessing.
6. Work one step at a time and tell the user briefly what you just did.

## Steps
1. Open https://developers.facebook.com and confirm the user is logged in with their **Facebook** account (not the "work.meta.com / organisation" login). Check that **My Apps** is visible. If the user is not registered as a developer, click through "Get Started" / register (accept terms, verify phone/email only if the user does it).
2. **My Apps → Create App.**
   - App name: `fresnel-ig-cli`. Contact email: the one pre-filled.
   - Use case: choose the one about managing messaging and content on **Instagram** (wording varies; "Other" → type **Business** is the older equivalent). No business portfolio is needed; skip it if optional.
3. In the app dashboard, open the **Instagram** product / use case and select **API setup with Instagram login**.
4. **Add the Instagram account:**
   - Go to **App roles → Roles → Instagram Testers** (or the "Add account" button on the Instagram API setup page) and add `fresnelmedia`.
   - Tell the user to accept the invite in Instagram: Settings → Apps and Websites → Tester Invites (on web: instagram.com/accounts/manage_access). Wait for them to confirm.
5. Back on **Instagram API setup with Instagram login → Generate access tokens**, click **Generate token** next to @fresnelmedia. The user may need to log in to Instagram and approve; they do that.
6. Make sure the token's permissions include:
   - `instagram_business_basic`
   - `instagram_business_content_publish`
   - `instagram_business_manage_comments`
   - `instagram_business_manage_insights`
   - `instagram_business_manage_messages`
   If a permission is not selectable in development mode, report which one.
7. **Stop.** Tell the user the token is displayed and they should copy it themselves. Do not copy it into chat.

## Done when
- The app `fresnel-ig-cli` exists, @fresnelmedia is an accepted tester, and a token has been generated and shown to the user.
- Report back: app name, which of the five permissions were available, and any step that deviated from this list.

## What the user does next (not you)
In their terminal, from the `instagram-agent-skill` repo:
```
python3 cli/ig.py login --token <TOKEN>
python3 cli/ig.py --pretty me
```
