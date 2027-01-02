# AGENTS.md

This public repository holds the ChaosClubCo profile page and the default community files. GitHub shows a default file on a ChaosClubCo repository that has no copy of its own, so one edit here can change what visitors see in many places.

## Layout

| Path | Where it appears |
| --- | --- |
| `profile/README.md` | The [ChaosClubCo](https://github.com/ChaosClubCo) page |
| `SECURITY.md`, `SUPPORT.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | Repositories without their own copy |
| `PULL_REQUEST_TEMPLATE.md` | New pull requests in repositories without their own template |
| `ISSUE_TEMPLATE/` | Issue forms. GitHub reads default forms only from `.github/ISSUE_TEMPLATE/` inside this repository |
| `LICENSE` | This repository only. GitHub does not pass a license on |
| `.devcontainer/` | The editor container for this repository only |

## Rules

- Everything here is public, history included. Add no private contact details, private repository names, internal plans or secrets.
- Write for any project. Don't name a tool or command as if every repository had it.
- Don't promise response times, rewards or support levels.
- In the profile page and the templates, link with full `https://github.com/ChaosClubCo/...` addresses, because that text is shown outside this repository. The other community files open inside it, so relative links work there.
- Keep the security path working: private vulnerability reporting, never a public issue.
- Changes to contact addresses, the license or the code of conduct are the owner's decision.

## Checking a change

There is no build or test. Before a pull request:

1. Open each link you changed.
2. Parse changed YAML forms. Each needs `name`, `description` and `body`.
3. Read the page as a stranger would, and check that each claim is true today.
4. Keep the file table in `README.md` in step with the files.
