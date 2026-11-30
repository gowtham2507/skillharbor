# SkillHarbor

**Working name:** SkillHarbor  
**Stage:** Publicly deployed static directory  
**Live site:** https://gowtham2507.github.io/skillharbor/  
**Source repository:** https://github.com/gowtham2507/skillharbor  
**One-line pitch:** Find Claude Skills, agents, plugins, project examples, and guides in one source-first directory.

## Problem hypothesis

Claude users discover skills and related repositories across documentation, GitHub, and community posts. A link often lacks quick context about its purpose, maintainer, or source. SkillHarbor pairs discovery with short descriptions and direct source links.

This is a product hypothesis, not a claim backed by completed interviews or market research. Existing directories already exist. The opportunity depends on useful source attribution, compatibility notes, maintenance history, and practical safety context.

## Intended users

- People new to Claude Skills who need a clear starting point.
- Claude Code users looking for skill, agent, and plugin repositories.
- Developers comparing examples before adding a resource to a project.

## Current build

- 42 curated public links across 11 categories, including agents and Claude-powered projects.
- Search and category filters across titles, descriptions, categories, and keywords.
- Saved items stored in the visitor's current browser.
- Optional live GitHub repository search by category and keyword, capped at 30 results per query.
- Official and community source labels, plus reminders to inspect code before installing.
- Static responsive site hosted with GitHub Pages.

The catalog is a manually researched starter set, not an exhaustive index of all public repositories. GitHub repository search checks names, descriptions, and readmes, not every file. Results may miss relevant projects or include unrelated ones. SkillHarbor does not crawl GitHub or automatically audit code or compatibility.

## Why it could be useful

The product hypothesis is that source-first context can reduce the time it takes to identify an appropriate resource. Future iterations could compare resources by use case, supported Claude surface, setup path, license, maintenance activity, and review status. Demand and willingness to pay are unvalidated.

## Validation plan

These are proposed next steps, not completed research:

1. Ask five Claude users to find a resource for a real task using their current approach.
2. Observe whether SkillHarbor helps them identify purpose, source, and setup faster.
3. Ask maintainers what listing details and correction process would be useful.
4. Add submissions only after defining moderation and review rules.
5. Consider automated refresh only if users return and ask for maintained listings.

## Roadmap

1. **Directory build:** Search, filters, saved links, curated resources, GitHub live search, and public hosting. Complete.
2. **Reviewed records:** Add source owner, license, last-reviewed date, compatible Claude product, setup path, and change history.
3. **Submissions:** Build a moderation queue and correction process after setting review rules.
4. **Maintained catalog:** Automate updates only after a manual review process works.

## Honest status

The current site is a public static directory. It has no backend, user accounts, analytics, automated repository crawler, moderation queue, partnerships, revenue, or measured user outcomes. Links point to their original sources. SkillHarbor is independent and is not affiliated with Anthropic.
