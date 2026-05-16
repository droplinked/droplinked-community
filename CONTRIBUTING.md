# Contributing to droplinked

Thanks for your interest in helping shape droplinked. This guide covers how we receive feedback, ship code, and credit contributors.

## TL;DR

| You want to… | Open a… |
|---|---|
| Report a bug | [Bug issue here](https://github.com/droplinked/droplinked-community/issues/new?template=bug_report.yml) |
| Request a feature | [Feature issue here](https://github.com/droplinked/droplinked-community/issues/new?template=feature_request.yml) |
| Report a security issue | Email `security@droplinked.com` — do NOT file publicly |
| Submit a code change | PR against the relevant product repo (see below) |
| Discuss roadmap / integrations | [Discussions](https://github.com/droplinked/droplinked-community/discussions) |

## Where the code lives

| Repo | What |
|---|---|
| `droplinked/droplinked-backend` | NestJS API serving droplinked.com |
| `droplinked/droplinked-shop-builder` | React shop builder UI |
| `droplinked/droplinked-checkout` | Checkout flow |
| `droplinked/Next-ShopFront` | Public storefront (Next.js) |
| `droplinked/web3-integration-services` | Onchain bridge service |
| `droplinked/3rdp-integration-services` | Third-party PSP/logistics integrations |

If unsure where to open a PR, [open an issue here](https://github.com/droplinked/droplinked-community/issues/new) and we'll route it.

## Pull request workflow

1. **Fork** the relevant product repo (or branch directly if you have access)
2. Branch from `main` — use a descriptive name like `fix/checkout-tax-rounding` or `feat/affiliate-share-modal`
3. Make your change. Keep PRs **small and focused** — one logical change per PR
4. Write a **conventional-commit** title:
   ```
   feat(checkout): support PYUSD payment rail
   fix(orders): tax rounding off-by-one on multi-currency orders
   chore(deps): bump @nestjs/cache-manager v3
   docs(readme): clarify environment variables
   ```
5. Description should explain **why** the change is needed and link any related issue
6. Open the PR as **draft** initially. Mark ready when CI is green
7. A maintainer will review within 2 business days

## Conventional-commit prefixes we use

| Prefix | Maps to changelog badge |
|---|---|
| `feat:` | 🟢 New Feature |
| `fix:` | 🐛 Bug Fix |
| `perf:` / `refactor:` | ✨ Improvement |
| `chore:` / `build:` / `ci:` | _(not shown in changelog)_ |
| `docs:` | _(not shown in changelog)_ |

Releases auto-aggregate merged PRs by prefix.

## Attribution

Every release entry lists contributor handles. If your PR ships in a release, you'll be credited by GitHub @-handle. If you'd prefer a different name, mention it in the PR description.

We **do NOT** use the `Co-Authored-By:` trailer.

## Code style

- TypeScript strict mode where applicable
- ESLint + Prettier — run `npm run lint` before pushing
- Tests required for non-trivial logic — Jest for backend, Vitest/RTL for frontend
- Don't introduce new dependencies without justification in PR description

## Security disclosure

If you discover a vulnerability, **DO NOT** file a public issue. Email **`security@droplinked.com`** with:

- Description of the vulnerability
- Steps to reproduce
- Affected component / URL
- Suggested mitigation (if any)

We'll acknowledge within 48 hours and coordinate disclosure. Responsible reporters are credited in the release entry that ships the fix.

## Code of conduct

Be respectful. Assume good intent. Critique ideas, not people. Anything else and a maintainer will close the thread.

## Questions

Open a [Discussion](https://github.com/droplinked/droplinked-community/discussions) or email `community@droplinked.com`.
