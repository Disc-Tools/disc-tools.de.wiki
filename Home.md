# Disc-Tools

Welcome to the wiki for **[Disc-Tools](https://disc-tools.de)** — Antonio's collection of fast, focused Discord utilities. Most tools work right in your browser with no install and no sign-up: look up users, servers, and invites, build embeds and webhooks, decode snowflakes, and generate timestamps, markdown, and colored text.

- **Website:** https://disc-tools.de
- **All tools:** https://disc-tools.de/tools/
- **Premium:** https://dash.disc-tools.de/premium
- **Developers:** https://developers.disc-tools.de
- **Support:** [support@disc-tools.de](mailto:support@disc-tools.de)
- **Reviews:** [Disc-Tools on Trustpilot](https://www.trustpilot.com/review/disc-tools.de)

See also: [[Tools]] · [[FAQ]]

## Tools

### Lookup and inspection

- [User Lookup](https://disc-tools.de/tools/user-lookup/) — look up a Discord user by ID: username, avatar, banner, badges, and account age.
- [Server Lookup](https://disc-tools.de/tools/server-lookup/) — inspect a server (guild) by ID.
- [Invite Lookup](https://disc-tools.de/tools/invite-lookup/) — resolve an invite code or link to see where it leads before joining.
- [Username History](https://disc-tools.de/tools/username-history/) — see previously recorded usernames for an account.
- [Username Checker](https://disc-tools.de/tools/username-checker/) — check whether a username is available. Login required; includes 2 free checks in total, and Premium removes the limit (unlimited checks).
- [Alt Lookup](https://disc-tools.de/tools/alt-lookup/) — look for possible alternate accounts.
- [Account Checker](https://disc-tools.de/tools/account-checker/) — run a quick check on an account.
- [Collectibles Inspector](https://disc-tools.de/tools/collectibles-inspector/) — inspect profile collectibles and decorations.
- [Avatar CDN](https://disc-tools.de/tools/avatar-cdn/) — get direct CDN links for avatars and other profile assets.
- [Server Icon & Banner Downloader](https://disc-tools.de/tools/server-assets/) — download a server's icon and banner.

### Builders and generators

- [Embed Builder](https://disc-tools.de/tools/embed-builder/) — design a Discord embed and copy the result.
- [Webhook Manager](https://disc-tools.de/tools/webhook-manager/) — create, edit, and send messages through Discord webhooks.
- [Emoji Stealer](https://disc-tools.de/tools/emoji-stealer/) — download custom emojis from a server.
- [Markdown Generator](https://disc-tools.de/tools/markdown-generator/) — format Discord markdown without memorizing the syntax.
- [Colored Text Generator](https://disc-tools.de/tools/colored-text/) — create colored text with ANSI code blocks. Note: colors render on Discord desktop and web; on mobile the same message shows as plain text.
- [Timestamp Generator](https://disc-tools.de/tools/timestamp-generator/) — create Discord timestamps that display in each reader's local time zone.
- [Color Picker](https://disc-tools.de/tools/color-picker/) — pick colors and copy the values you need for embeds and roles.

### Utilities

- [Snowflake Decoder](https://disc-tools.de/tools/snowflake-decoder/) — decode a Discord snowflake ID to see when it was created.
- [Link Cleaner](https://disc-tools.de/tools/link-cleaner/) — strip tracking parameters from links before sharing them.

## Premium

Premium unlocks extra capacity — for example, unlimited [Username Checker](https://disc-tools.de/tools/username-checker/) checks instead of the 2 free checks included with a login. See [dash.disc-tools.de/premium](https://dash.disc-tools.de/premium) for current plans and details.

## Support

- Email: [support@disc-tools.de](mailto:support@disc-tools.de)
- Found a bug or have an idea? Open an issue in this repository, or email support.
- Happy with Disc-Tools? A review on [Trustpilot](https://www.trustpilot.com/review/disc-tools.de) helps a lot.

## Developers

Building something on top of Disc-Tools? Start at [developers.disc-tools.de](https://developers.disc-tools.de).

## Contributing and deployment notes

These are general, public-safe notes for contributors:

- Keep changes small and focused, and describe what changed and why in your commit or pull request.
- Test your change before it goes live. The usual flow is: deploy to production first, verify it works there, and only then push the corresponding code to GitHub so the repository matches what is live.
- Never commit secrets — no API keys, tokens, passwords, or private configuration. Secrets belong in the hosting environment's configuration, not in the repository or this wiki.
- The backend runs separately from the public website, in its own persistent storage managed through the hosting panel. Treat frontend and backend changes as separate deploys, and do not assume a frontend push updates the backend (or vice versa).
- If you are unsure whether something is safe to document publicly, leave it out and ask the maintainer first.

---

Disc-Tools is an independent project and is not affiliated with or endorsed by Discord Inc.
