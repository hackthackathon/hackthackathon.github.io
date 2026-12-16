# Contributing to Hack the Hackathon

Hack the Hackathon (HtH) is an unconference series and an interdisciplinary community of researchers, organizers, and participants. We study hackathons, design better ones, and share what we learn. We come from academia, industry, non-profits, and government.

**You don't need to write code to contribute here.** Many of our most valuable contributions are a definition, a paper, a dataset, a survey instrument, or a tool to make running an event easier.

This guide applies to every repository in the [`hackthackathon`](https://github.com/hackthackathon) organization. Some repositories may have their own `CONTRIBUTING.md` with extra, project-specific detail, prioritize those where applicable.

---

## Table of contents

- [Ways to contribute](#ways-to-contribute-pick-your-path)
- [Where things live](#where-things-live)
- [The standard workflow (for Git users)](#the-standard-workflow-for-git-users)
- [Contributing research data](#contributing-research-data)
- [Contributing published work](#contributing-published-work)
- [Proposing a new tool or repository](#proposing-a-new-tool-or-repository)
- [What happens after you contribute](#what-happens-after-you-contribute)
- [Credit and citation](#credit-and-citation)
- [Licensing](#licensing)
- [Code of Conduct](#code-of-conduct)
- [Getting help](#getting-help)

---

## Ways to contribute

| If you are: | You could... | Start here |
|---|---|---|
| **A researcher** | Share a paper, preprint, dataset, survey instrument, or method | [Published work](#contributing-published-work), [Research data](#contributing-research-data) |
| **An organizer** | Add a term to the Hacktionary, improve the event template, share a planning artifact (timeline, budget, rubric) | [Hacktionary](https://github.com/hackthackathon/hacktionary), [Cookiecutter template](https://github.com/hackthackathon/hackathon-template-cookiecutter), or add your own tool |
| **A developer** | Fix bugs, improve tooling, build a tool that supports hackathon research | [Git workflow](#the-standard-workflow-for-git-users) |
| **Brand new to all of this** | Say hello on Discord, attend a workshop, or pick an issue labeled `good first issue` if available | [Getting help](#getting-help) |

We otherwise encourage you to get involved in hackathons by mentoring, volunteering at a workshop, presenting your work, sponsoring an event, and/or joining our yearly conference Hack the Hackathon. See the [Join Us page](https://hackthehackathon.org/join-us/).

---

## Where things live

| Repository | What it is | Good for |
|---|---|---|
| [`hackthackathon.github.io`](https://github.com/hackthackathon/hackthackathon.github.io) | Source for [hackthehackathon.org](https://hackthehackathon.org), built with [Nikola](https://getnikola.com/). Pages are Markdown files in `pages/`. | Event pages and resource listings |
| [`hacktionary`](https://github.com/hackthackathon/hacktionary) | A glossary of terms that are unique to hackathons, or that mean something particular in a hackathon context. Each term is one Markdown file in `content/`. | Adding or refining definitions |
| [`hackathon-template-cookiecutter`](https://github.com/hackthackathon/hackathon-template-cookiecutter) | A [Cookiecutter](https://cookiecutter.readthedocs.io/) template that scaffolds a hackathon website and its technical setup. Has its own detailed `CONTRIBUTING.md`. | Python/templating improvements, organizer-facing features |

You can browse everything in the [organization's repository list](https://github.com/orgs/hackthackathon/repositories).

Outside GitHub:

- **[Zenodo community](https://zenodo.org/communities/hack_the_hackathon/)** for citable outputs with DOIs (papers, datasets, survey instruments, slides)
- **[Zotero group library](https://www.zotero.org/groups/5538025/hackathons_for_humans)** for a shared bibliography of hackathon research
- **[Hackathon Planning Kit](https://hackathon-planning-kit.org)** for practical organizing guides

---

## Hacktionary Contribution Example

You can do all of this in your browser. Here's how to add a new term to the [hacktionary](https://github.com/hackthackathon/hacktionary):

1. Open the [term template](https://github.com/hackthackathon/hacktionary/blob/main/content/_template_.md) and copy its contents.
2. Go to the [`content/` folder](https://github.com/hackthackathon/hacktionary/tree/main/content) and click **Add file > Create new file**.
3. Name the file after your term in lowercase with hyphens, for example `demo-day.md`.
4. Paste the template and fill in the `Title`, `Date`, `Category` (usually `Definition`), any synonyms, and your definition. If you can, cite a source.
5. Commit your changes. GitHub will offer to fork the repository and open a pull request for you. Accept, add a sentence explaining your addition, and submit.

A maintainer will review it when they're able!

> **Hacktionary scope reminder:** We only define words that are *unique to* hackathons or that carry a *special meaning* in a hackathon context. "Venue" and "fundraising" matter for hackathons, but they mean the same thing there as anywhere else, so they're out of scope.

---

## Git Workflow

### 1. Start with an issue

For anything larger than a small fix, **open an issue first** in the relevant repository. That way nobody spends a weekend building something that's already in progress or that doesn't fit the project. Describe what you want to change and why. For research-related changes, include a reference or a sentence of context.

Looking for something to work on? Filter issues by `good first issue` or `help wanted`. Labels may not be available at this time.

### 2. Fork, branch, and commit

```bash
# Fork the repo on GitHub, then:
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
git remote add upstream https://github.com/hackthackathon/<repo-name>.git

# Create a descriptively named branch
git switch -c add-term-demo-day      # or fix-broken-link, docs-event-template, etc.

# Make your changes, then commit
git add .
git commit -m "Add 'demo day' to the Hacktionary"
git push origin add-term-demo-day
```

**Commit messages:** Write a short summary in the imperative mood ("Add…", "Fix…", "Update…"). If you like [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`), use them, but we don't require it.

### 3. Open a pull request

Open a PR against the `main` branch. A good PR description:

- **Explains *why*** as well as what changed
- **Links the issue** it addresses (`Closes #12`)
- **Includes a screenshot** for any visual change to the website or template
- **Cites sources** for any research claim or definition

Small, focused PRs get reviewed faster than large ones. If you're unsure, open a **draft PR** early and ask for feedback.

### 4. Preview your changes (optional but appreciated)

- **Website:** `pip install "nikola[extras]"`, then `nikola build && nikola serve` from the repo root
- **Hacktionary:** see the repo's `requirements.txt` and `Makefile` (built with [Pelican](https://getpelican.com/))
- **Cookiecutter template:** follow the setup steps in that repo's `CONTRIBUTING.md`

---

## Contributing research data

Hackathon data is almost always **data about people**. We hold data contributions to a higher bar than code, because careless data sharing can harm participants and damage the trust that makes hackathon research possible.

**Before you share any dataset, confirm that:**

- [ ] **You have the right to share it.** Participants consented to their data being shared or reused in this form, and your ethics approval (IRB, ethics board, or equivalent) permits it, and if your data has a time limit, that it is within that limit (and removed once that limit is up).
- [ ] **It contains no personally identifiable information (PII).** That means no names, emails, usernames, photos, voice recordings, IP addresses, or free-text answers that could reveal identity.
- [ ] **Indirect identifiers have been handled.** In a small event, a combination like "the only female data scientist from Norway" can identify someone. Aggregate or remove small groups (a common rule of thumb is to suppress groups smaller than 5).
- [ ] **Sensor and location data have been treated with extra care.** Movement traces, badge pings, and similar data are highly identifying even without names.

**Every dataset needs a `README.md` (or `metadata.json`) that describes:**

- **The event:** name or anonymized label, date, format (in person, online, or hybrid), duration, and approximate number of participants
- **Collection:** what was collected, how, when, and by whom
- **Consent and ethics:** the consent basis and the approval reference, if you have one
- **Variables:** a data dictionary listing each field, its meaning, units, and allowed values
- **Processing:** what was cleaned, aggregated, or removed to anonymize the data
- **Limitations:** known biases, missing data, and response rates
- **License and citation:** how others should cite your dataset such as if there are any such as a paper the data is connected to or published in conjunction with

**Prefer a DOI over a repository upload.** Large or sensitive datasets belong on [Zenodo](https://zenodo.org/communities/hack_the_hackathon/) or your institution's data repository, not in Git. Link to them from GitHub instead. Zenodo also supports restricted-access records if your data can only be shared on request.

If you're unsure whether something is safe to share, **ask before you upload.** Post in Discord or open an issue that describes the data without attaching it. Removing data from Git history after the fact is hard, and it's never fully reliable.

---

## Contributing published work

Help us build the most complete picture of hackathon research:

1. **Add it to our Zenodo community.** Upload (or link) your paper, preprint, poster, slides, survey instrument, or dataset to the [Hack the Hackathon Zenodo community](https://zenodo.org/communities/hack_the_hackathon/). You'll get a citable DOI if you don't already have one.
2. **Add it to the shared bibliography.** Join our [Zotero group library](https://www.zotero.org/groups/5538025/hackathons_for_humans) and add the reference with full metadata, the DOI, and tags.
3. **Tell people about it.** Share it in Discord, and consider presenting it at the next workshop or conference.

We especially welcome **null results, failed interventions, and practitioner reports.** The field learns from what didn't work, too.

---

## Proposing a new tool or repository

Built something useful for hackathon research or organizing? We'd love to host it, or link to it if you'd rather keep it in your own organization.

Open an issue (or start a thread in Discord) that covers:

- **What problem it solves** and who it's for
- **Its current state** (idea, prototype, or in use at real events)
- **Who will maintain it.** We ask every hosted repository to have at least one named maintainer.
- **The license** you intend to use

New repositories should launch with a `README.md`, a `LICENSE`, and ideally a `CITATION.cff` so that researchers who use your tool can cite it properly.

---

## What happens after you contribute

- **A maintainer will respond within about a month** to the best of our abilities. We're a volunteer community spread across many time zones. If your PR has gone quiet, a friendly ping on the PR or in Discord is welcome.
- **Expect conversation, not just approval.** Reviewers may ask questions or suggest changes. That's normal, and it means we're taking your work seriously.
- **Reviewing is contributing.** You don't need to be a maintainer to leave helpful comments on someone else's PR.

---

## Credit and citation

We want contributors, especially early-career researchers, to receive visible credit for their work.

- **Software:** repositories with a `CITATION.cff` list their authors. If you make a substantial contribution, add yourself in your PR (include your ORCID if you have one).
- **Content and definitions:** contributors are acknowledged through Git history and, where the project supports it, in a contributors list.
- **Datasets and papers:** these are cited through their own DOIs.

---

## Licensing

**Each repository should have its own license, so check the `LICENSE` file of the repo you're contributing to.** At the time of writing:

| Project | License |
|---|---|
| Website text (hackthehackathon.org) | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Images and other media may carry separate rights. |
| Hacktionary content | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The site theme is GPL. |
| Hackathon Cookiecutter Template | [MIT](https://github.com/hackthackathon/hackathon-template-cookiecutter/blob/main/LICENSE) |

By submitting a contribution, you agree that it will be licensed under the license of the repository you contribute to, and you confirm that you have the right to submit it under that license. **Don't contribute text, figures, or data you don't have the rights to share.** That includes figures from paywalled papers.

---

## Code of Conduct

We are committed to providing a friendly, safe, and welcoming environment for everyone, regardless of background, discipline, career stage, or level of technical experience. All contributors are expected to follow our [Code of Conduct](https://hackthehackathon.org/docs/codeofconduct.pdf) in every community space: GitHub, Discord, workshops, and calls.

If you experience or witness unacceptable behavior, please contact the community admins privately on Discord or through email: [contact@hackthehackathon.org](contact@hackthehackathon.org).

---

## Getting help

- 💬 **[Discord](https://discord.gg/4HuSh5y44U):** the fastest way to ask questions, find collaborators, and see what's happening. Our shared calendar of events lives here too.
- 🐛 **GitHub Issues:** for bugs, feature ideas, and content suggestions in a specific repository
- 🗓️ **Upcoming events:** see [hackthehackathon.org/events](https://hackthehackathon.org/events/)
- ✉️ **Email:** [contact@hackthehackathon.org](contact@hackthehackathon.org)
- 🔗 **[LinkedIn group](https://www.linkedin.com/groups/13177303/)**

Thank you for helping us hack the hackathon. 💜