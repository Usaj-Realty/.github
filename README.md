# Usaj Realty

This is Usaj Realty's GitHub organization. All the code, automations and internal tools that run the business are kept here. We're building our own operating system piece by piece, so we rely less on outside software subscriptions.

Usaj is pronounced "you-say." It's a family name, not an acronym, so write **Usaj**, never "USAJ."

---

## How we work

1. **Usaj owns the code.** Every repository that runs part of the business lives in this organization. Agencies and freelancers work here as invited collaborators. They don't keep Usaj code in their own accounts.
2. **One repository per system.** If something deploys or changes on its own schedule, it gets its own repo.
3. **Every repository has a README.** Use the template below. If a repo has no README, it isn't done.
4. **Secrets never go in code.** API keys, passwords and tokens belong in GitHub Actions secrets, Heroku config vars or the hosting provider's settings. If a secret is committed by mistake, rotate it right away and tell an owner.
5. **Access is given through teams, not to individuals.** People get the least access their work needs.
6. **Work through pull requests.** Branch off `main`, open a pull request, and say what changed and why. Changes that affect the live website or a production app get a second set of eyes before they deploy.

---

## Teams and access

| Team | Who | Access |
|---|---|---|
| `usaj-admins` | Usaj Realty owners | Admin on everything; organization owners |
| `turnkey` | TurnKey Website Design (website developer) | Write on the website repo |
| `bara` | Bara Agency (automations and integrations) | Write on the `app-` and `automation-` repos they maintain |

The default for members is **no access**. A repo is visible to you only if one of your teams has been added to it.

**To get access:** ask an owner. Include your GitHub username, the repo, and the access level you need.
**Offboarding:** when an engagement ends, the person is removed from their team and from the organization the same week.

---

## Repository map

| Repository | What it is | Maintained by | Status |
|---|---|---|---|
| `.github` / `.github-private` | Organization profile, shared templates and conventions | Usaj | Active |
| `site-usajrealty-theme` | WordPress theme for usajrealty.com. Deploys to WP Engine, staging first. Content stays in WordPress | TurnKey | Moving in from TurnKey |
| `app-usaj-production` | Heroku app for integrations and automations. Not the website | Bara | Moving in from Bara |
| `automation-*` | Scripts, Zapier code steps and integrations, one repo per workflow family | Bara | To be created |
| `claude-skills` | Usaj Realty's custom Claude skills, with version history | Usaj | To be created |
| `app-*` | Internal tools that replace outside subscriptions | As assigned | Future |

Keep this table up to date whenever a repo is added, renamed or archived.

---

## Naming

- Lowercase kebab-case: `app-agent-scorecard`, not `AgentScorecard`.
- Prefixes:
  - `site-` for websites and themes
  - `app-` for deployed applications
  - `automation-` for scripts and integrations
  - `docs-` for documentation-only repos
- Add GitHub **topics** to each repo (for example `website`, `heroku`, `zapier`, `follow-up-boss`) so the org is searchable.
- When a repo is retired, archive it instead of deleting it.

---

## README template for every repository

```markdown
# <repo name>

**What it does:** one or two sentences.
**Owner at Usaj:** <name>
**Maintained by:** <person or agency>
**Status:** active | paused | archived

## How it runs
Where it's hosted, how it deploys (manual, push to main, staging first) and where staging lives.

## Secrets and config
Which secrets it needs (names only, never values) and where they're stored.

## Connected systems
What it reads from or writes to (Follow Up Boss, WordPress, Zapier, Google, etc.).

## Common tasks
How to make a change, roll back, and check that it's working.

## Contacts
Who to call when it breaks.
```

---

## Security

- Two-factor authentication is required for everyone in this organization.
- Use your own GitHub account. Never share a login.
- Deploy keys and tokens are scoped to a single repo and rotated when someone with access leaves.

*Questions about this organization go to the Usaj Realty owners.*
