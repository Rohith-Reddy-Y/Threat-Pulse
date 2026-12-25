# Contributing to ThreatPulse

Thanks for helping! Bug reports, new sources, detection rules and code are all welcome.

## Reporting bugs and ideas

Open a GitHub issue with:
- what you did, what you expected and what happened
- logs or screenshots, with any keys, tokens or personal data removed

Security vulnerabilities: please **do not** open a public issue. See [SECURITY.md](SECURITY.md).

## Development setup

```bash
git clone https://github.com/<you>/ThreatPulse.git
cd ThreatPulse
npm ci
cp .env.example .env
npm run dev        # restarts on file changes
```

The app runs at http://localhost:3000. Most features work without any API keys; AI, Jira, GitHub and email features switch on when their keys are set.

## Pull requests

1. Create a branch from `main`.
2. Keep changes focused: one fix or feature per pull request.
3. Add or update tests in `tests/` for behaviour you change, and run `npm test` (all suites must pass).
4. Describe what changed and why in the pull request.

## Code guidelines

- Plain Node.js (CommonJS) on the server and vanilla JavaScript in the browser: no frameworks or build step.
- Every outbound HTTP request that uses a URL from a source, an article or a user must go through `src/net-guard.js` (`safeGet`), which blocks internal addresses.
- New routes need an entry in the authorization matrix in `tests/authz-matrix.test.js`.
- Text from articles is untrusted: escape it in HTML, and treat it as data (never instructions) in AI prompts.
- Never commit secrets, real `.env` files or database files.

## Adding a source

Built-in sources live in `src/feeds/default-sources.js`. Prefer an official RSS/Atom feed or API; add a scraper selector only when a site has no feed.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
