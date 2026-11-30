# SkillHarbor

**Working name:** SkillHarbor  
**Stage:** Local directory build, ready for public static hosting  
**One-line pitch:** Find Claude Skills, plugins, learning guides, and source repositories in one searchable, source-first directory.

## Problem hypothesis

Claude users find skills and related repositories across documentation, GitHub, and community posts. A bare link list does not explain what a resource is for, who maintains it, or where its source lives. SkillHarbor pairs discovery with short descriptions and direct source links.

This is a problem hypothesis, not a claim backed by completed interviews or market research. Existing directories already exist, so the opportunity depends on being more useful through clear source attribution, compatibility notes, update history, and practical safety context.

## Intended users

- People new to Claude Skills who need a clear starting point.
- Claude Code users looking for skill and plugin repositories.
- Developers comparing examples before adding a repository to a project.

## Product approach

Each entry should answer four questions: What is it? What is it useful for? Who maintains it? Where is the canonical source? Future versions could add install guidance, product compatibility, last-reviewed dates, maintainer activity, and a transparent community submission and review process.

## What is included in this build

- Search across resource names, descriptions, categories, and keywords.
- Category filters for YouTube, video editing, animation and design, app building, research, trading and finance, documents and data, plugins and work, agents, Claude projects, and official guides.
- Saved items stored locally in the user's browser.
- 42 curated links to public repositories, skill collections, agent references, Claude project examples, and official guides.
- Live GitHub repository search links for broader category discovery.
- Live, on-demand GitHub repository search by category and keyword, capped at 30 results per query.
- Source labels and a visible reminder to inspect third-party code before installing it.
- Responsive layout for desktop and mobile.

The current catalog is a manually researched starting set, not an exhaustive index of every public repository. The on-demand GitHub search lets visitors find more public repositories by name, description, or readme. It does not index individual files or guarantee all skills are found. SkillHarbor does not crawl GitHub or automatically verify code or compatibility.

## Why it could be useful

The core value is lower-friction discovery with provenance. A future directory could help users compare resources by job, install path, Claude product compatibility, license, maintenance activity, and review status. This could support a free public directory with paid team curation or private catalogs later, but both demand and willingness to pay need validation first.

## Validation plan

1. Ask five Claude users to find a skill for a specific task using their current approach.
2. Observe whether this directory helps them identify the source, purpose, and setup path faster.
3. Ask maintainers what listing details are useful and how corrections should work.
4. Add community submissions only after defining moderation and review rules.
5. Consider a maintained index only if users return and ask for fresh, trustworthy listings.

These are proposed next steps. They have not been completed.

## Roadmap

1. **Directory build:** Search, category filters, saved links, source descriptions, curated repositories, and live public GitHub searches. Built here.
2. **Reviewed records:** Add source owner, license, last reviewed date, supported Claude surface, setup path, and change history for each listing.
3. **Submissions:** Add a moderation queue with clear inclusion criteria and a way for maintainers to claim or correct listings.
4. **Maintained index:** Automate updates only after a manual review process is working and the repository data can be checked reliably.

## Public launch requirements

The current static page can be hosted without a backend. A public launch needs a GitHub account or organization to own the website repository and a static hosting destination. A custom domain is optional. To become a maintained product, SkillHarbor also needs repository review standards, a recurring link and metadata check, and a way to handle corrections or submissions.

## Honest status

This is a local, static website build. It has no backend, user accounts, analytics, automated repo crawler, moderation queue, partnerships, revenue, or public deployment. Its links point to the linked organizations' own public resources; SkillHarbor is independent and is not affiliated with Anthropic. See LAUNCH_REQUIREMENTS.md for the concrete steps remaining.
