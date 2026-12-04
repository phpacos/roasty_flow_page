# Eleventy Blog Implementation Plan

Status: planned, not implemented  
Repository: `phpacos/roasty_flow_page`  
Target hosting: GitHub Pages  
CMS: Pages CMS  
Static site generator: Eleventy

## 1. Objective

Add an SEO-ready blog without turning the current static landing page into a database-backed application.

The finished workflow should let Paulo publish an article from this chat with a short prompt. A normal content-only article must require:

1. One short publishing instruction file to be read by the agent.
2. One Markdown article to be created or edited.
3. One validation command.
4. One build command.
5. One commit and push when the prompt explicitly says to publish.

The agent should not need to reread the landing-page HTML, CSS, implementation history, or this full plan for routine articles.

## 2. Decisions

### Chosen stack

- Eleventy generates static HTML.
- Nunjucks provides layouts and reusable SEO templates.
- Markdown stores articles.
- Pages CMS provides a browser editor backed by the GitHub repository.
- GitHub Actions builds `_site/` and deploys it to GitHub Pages.
- Git remains the source of truth. No production database or API is introduced.

### Why this architecture

- The published site remains static, fast, crawlable, and inexpensive.
- Every content change is versioned as a Git commit.
- The landing page can keep its current design.
- Articles can be written from ChatGPT/Codex or Pages CMS without maintaining two content stores.
- The CMS edits content files; Eleventy owns rendering and SEO.

### Explicit non-goals for the first implementation

- No comments system in the first implementation phase.
- No user accounts on the public site.
- No server-side search.
- No database.
- No page builder for rearranging the landing-page design.
- No automatic AI publishing without validation.
- No migration to WordPress, React, Next.js, or another application framework.

## 3. Proposed repository structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy-pages.yml
├── .pages.yml
├── BLOG_IMPLEMENTATION_PLAN.md
├── docs/
│   └── ARTICLE_WORKFLOW.md
├── scripts/
│   ├── new-article.mjs
│   ├── validate-articles.mjs
│   └── validate-output.mjs
├── src/
│   ├── _data/
│   │   ├── navigation.json
│   │   └── site.json
│   ├── _includes/
│   │   ├── layouts/
│   │   │   ├── base.njk
│   │   │   ├── landing.njk
│   │   │   └── post.njk
│   │   └── partials/
│   │       ├── footer.njk
│   │       ├── head.njk
│   │       ├── header.njk
│   │       └── post-card.njk
│   ├── assets/
│   │   ├── blog/
│   │   └── existing landing-page assets
│   ├── blog/
│   │   └── index.njk
│   ├── posts/
│   │   ├── posts.11tydata.js
│   │   └── YYYY-MM-DD-example-slug.md
│   ├── 404.njk
│   ├── feed.xml.njk
│   ├── index.njk
│   ├── robots.txt.njk
│   ├── sitemap.xml.njk
│   └── styles.css
├── eleventy.config.js
├── package.json
└── package-lock.json
```

Generated `_site/` must be ignored by Git. GitHub Actions will publish it as an artifact.

## 4. Migration strategy

The migration must preserve the existing landing page before adding blog functionality.

### Phase A: capture the baseline

- Record the current live URLs, metadata, screenshot dimensions, and major responsive breakpoints.
- Save desktop and mobile reference screenshots.
- Confirm the current landing page, privacy link, CTA links, `robots.txt`, sitemap, and 404 page.
- Confirm that no URL changes during the Eleventy migration.

### Phase B: move the existing page into Eleventy

- Move `index.html` to `src/index.njk` without rewriting its copy or layout.
- Move `404.html`, `styles.css`, and `assets/` under `src/`.
- Extract only repeated shell elements into `base.njk`, `head.njk`, `header.njk`, and `footer.njk`.
- Configure passthrough copying for images and other static assets.
- Set the Eleventy output directory to `_site`.
- Build and compare the generated landing page with the current live page.
- Do not add the CMS until visual parity is confirmed.

### Phase C: add the blog presentation layer

- Add `/blog/` as the article index.
- Add the article layout and article cards.
- Add previous/next article navigation only if it remains useful with a small library.
- Add a restrained CTA back to Guruless Business Builders at the end of each article.
- Keep the acidic, practical, anti-guru voice; avoid making every paragraph a sales pitch.
- Make article typography comfortable for long-form reading.

### Phase D: add automated SEO output

- Generate canonical URLs, social metadata, structured data, sitemap entries, and RSS entries from article data.
- Keep all essential article content in the generated HTML response.
- Validate each built page before enabling deployment.

### Phase E: connect Pages CMS

- Add `.pages.yml` only after the Markdown schema is stable.
- Expose the article collection and selected site settings.
- Do not expose layout files, scripts, or arbitrary HTML through the CMS.
- Test creating, editing, drafting, and publishing one sample article.

### Phase F: switch GitHub Pages to the build workflow

- Add the GitHub Actions workflow.
- Change the GitHub Pages source from branch/root publishing to GitHub Actions.
- Deploy `_site/` with the official Pages artifact and deployment actions.
- Confirm the GitHub project path `/roasty_flow_page/` still works.
- Keep a rollback path to the final static commit before the migration.

## 5. Eleventy configuration contract

Use the current stable Eleventy release at implementation time and pin the resolved dependency in `package-lock.json`.

Expected configuration:

- Input: `src`
- Output: `_site`
- Includes: `src/_includes`
- Data: `src/_data`
- Template formats: Nunjucks, Markdown, and HTML as needed
- HTML template engine: Nunjucks
- Markdown template engine: Nunjucks
- Passthrough: `src/assets`, `src/styles.css`, and any required static verification files
- Path prefix: `/roasty_flow_page/` until a custom domain is connected
- Production environment: `ELEVENTY_ENV=production`

Required filters and helpers:

- Absolute canonical URL builder.
- GitHub Pages path-prefix-safe URL helper.
- Human-readable date formatter.
- ISO date formatter.
- Reading-time estimator.
- HTML/XML escaping helpers where the template context requires them.
- Article collection sorted newest first.
- Production collection that excludes drafts and future-dated articles.

Prefer small local filters over a large plugin collection. Add a dependency only when it replaces meaningful, well-tested work.

## 6. Global site data

`src/_data/site.json` should own values reused across templates:

```json
{
  "name": "Guruless Business Builders",
  "shortName": "Guruless Builders",
  "url": "https://phpacos.github.io",
  "pathPrefix": "/roasty_flow_page",
  "language": "en",
  "defaultDescription": "",
  "defaultSocialImage": "/roasty_flow_page/assets/roasty-flow-hero.png",
  "author": {
    "name": "Paulo Costa",
    "jobTitle": "Founder of Guruless Business Builders and creator of Roasty Flow"
  },
  "communityUrl": "https://www.skool.com/guruless-business-builders-6875/about"
}
```

The implementation should fill the final default description and preserve the existing tracked campaign parameters where appropriate.

## 7. Article content model

Each article is one Markdown file under `src/posts/`.

### Minimal article front matter

```yaml
---
title: "A specific, useful article title"
description: "A self-contained search description written for humans."
date: 2026-12-04
updated: 2026-12-04
primaryKeyword: "example search phrase"
tags:
  - focus
  - online business
draft: true
image: "/roasty_flow_page/assets/blog/example.webp"
imageAlt: "Accurate description of the article image"
---
```

The Markdown body follows the front matter. It must not contain another H1 because the article layout renders the title as the H1.

### Defaults supplied by `posts.11tydata.js`

The directory data file should provide these values so articles do not repeat them:

- `layout: layouts/post.njk`
- `author: Paulo Costa`
- `tags` includes the internal `posts` collection tag
- permalink derived from the filename slug: `/blog/<slug>/`
- default CTA from global site data
- `Article` structured-data defaults
- default social image when an article-specific image is absent

### Required fields

- `title`
- `description`
- `date`
- `primaryKeyword`
- `draft`
- Markdown body

### Optional fields

- `updated`
- topical tags
- `image`
- `imageAlt`
- `seoTitle` when the visible title is unsuitable for search snippets
- `canonical` only for intentionally republished content

Do not add a `keywords` meta tag. The keyword field guides writing and validation; it is not emitted as obsolete metadata.

## 8. Draft and publication rules

- New articles default to `draft: true`.
- Production builds exclude drafts from output, collections, sitemap, and RSS.
- Local development may render drafts with a visible draft banner and `noindex`.
- A prompt containing “publish” changes the intended article to `draft: false`, runs all checks, and authorizes the normal commit-and-push workflow for that article.
- A prompt containing “draft” or “write” without “publish” must not push the article live.
- Future-dated articles remain unpublished unless a later implementation explicitly adds scheduled publishing.

## 9. SEO requirements

Every article page must generate:

- One descriptive H1.
- Unique `<title>`.
- Unique meta description.
- Absolute canonical URL.
- Open Graph title, description, image, type, and URL.
- Twitter card metadata.
- `Article` JSON-LD with headline, description, dates, image, author, and publisher.
- `BreadcrumbList` JSON-LD.
- Crawlable internal links using normal `<a href>` elements.
- Image width, height, loading strategy, and accurate alt text.
- A clear published date and updated date when applicable.
- A useful CTA that does not obscure the article.

Site-wide generated files:

- `/sitemap.xml`
- `/feed.xml`
- `/robots.txt`
- `/blog/`
- `/404.html`

SEO quality rules:

- Search intent comes before keyword repetition.
- Titles and descriptions must accurately represent the article.
- No invented statistics, testimonials, studies, or product behavior.
- Time-sensitive claims require current primary sources.
- External sources should be linked near the claims they support.
- Prefer descriptive link text over “click here.”
- Use H2 and H3 headings in a logical hierarchy.
- Avoid generic introductions that delay the useful answer.
- Add internal links only when they help the reader continue a real task.

## 10. Pages CMS configuration plan

The initial `.pages.yml` should expose one article collection and a narrowly scoped settings file.

Conceptual configuration:

```yaml
media:
  input: src/assets/blog
  output: /roasty_flow_page/assets/blog
  categories: [image]
  rename: safe

content:
  - name: posts
    label: Articles
    type: collection
    path: src/posts
    filename: "{year}-{month}-{day}-{primary}.md"
    create:
      label: New article
    view:
      fields: [title, date, draft]
      primary: title
      sort: [date, title]
      search: [title, primaryKeyword, tags]
      default:
        sort: date
        order: desc
    fields:
      - name: title
        type: string
        required: true
      - name: description
        type: text
        required: true
      - name: date
        type: date
        required: true
      - name: updated
        type: date
      - name: primaryKeyword
        type: string
        required: true
      - name: tags
        type: string
        list: true
      - name: draft
        type: boolean
        default: true
      - name: image
        type: image
      - name: imageAlt
        type: string
      - name: body
        type: rich-text
        required: true
```

The exact filename tokens must be checked against the current Pages CMS reference during implementation. Do not reshape existing content merely to satisfy the CMS.

Pages CMS commits content but does not deploy it. A save to `main` triggers the GitHub Actions build. Drafts remain excluded by Eleventy even though their files exist in Git.

## 11. Prompt-to-publish workflow

### Minimal prompt

```text
Publish an article about <topic>.
Primary keyword: <keyword>.
Angle: <optional angle>.
```

Everything except the topic may be omitted. When omitted, the agent should infer a reasonable audience, keyword, angle, tags, description, and CTA from the established blog strategy.

### Useful optional prompt fields

- Audience
- Primary keyword
- Search intent
- Point of view or argument
- Required factual sources
- Internal page to promote
- Target length
- Article-specific image request
- Draft or publish

### Examples

```text
Draft an article about why website blockers fail when the work is unclear.
```

```text
Publish an article about planning browser work before opening tabs.
Primary keyword: how to avoid internet distractions while working.
CTA: Roasty Flow.
```

```text
Update the article “Why Website Blockers Fail” with the optional domain-blocking feature. Publish it.
```

## 12. Low-token agent workflow

Create `docs/ARTICLE_WORKFLOW.md` during implementation. Keep it short and operational. It becomes the only required instruction file for ordinary article work.

For a new article, the agent should:

1. Read `docs/ARTICLE_WORKFLOW.md`.
2. Read `src/_data/site.json`.
3. Read at most two recent or closely related articles for voice and internal-link context.
4. Search the rest of `src/posts/` with `rg` rather than loading every article.
5. Browse the web only when the requested topic needs current or source-backed facts.
6. Run `npm run article:new -- --title "..."` to create the correctly named scaffold.
7. Write only the new Markdown file and any requested article image.
8. Run `npm run article:check -- <article-path>`.
9. Run `npm run build`.
10. Inspect the generated article HTML and metadata.
11. For content-only changes, skip a full-site visual review unless the article uses new markup or media behavior.
12. If the prompt says publish, commit only the relevant article assets and push.

For an article update, the agent should read only the workflow file, site data, target article, and files directly referenced by the target article.

The routine workflow must not require reading:

- `BLOG_IMPLEMENTATION_PLAN.md`
- the full landing-page template
- the full stylesheet
- unrelated posts
- Git history

unless the requested change genuinely depends on them.

## 13. Scripts and commands

Planned `package.json` commands:

```json
{
  "scripts": {
    "start": "eleventy --serve",
    "build": "cross-env ELEVENTY_ENV=production eleventy",
    "article:new": "node scripts/new-article.mjs",
    "article:check": "node scripts/validate-articles.mjs",
    "site:check": "node scripts/validate-output.mjs",
    "check": "npm run article:check && npm run build && npm run site:check"
  }
}
```

Implementation notes:

- On Windows, use a cross-platform environment-variable helper or Eleventy configuration that avoids shell-specific syntax.
- `article:new` must slugify safely, prevent overwrites, create front matter, and default to `draft: true`.
- `article:check` accepts an optional path. When provided, validate only that article for faster routine work.
- `site:check` validates generated output rather than source templates.

### Article validation

Errors should block publication:

- Missing required front matter.
- Invalid date.
- Duplicate output URL or slug.
- Empty body.
- H1 inside the Markdown body.
- Missing referenced image.
- Image without alt text.
- Published article with a future date.
- Broken internal link to a generated page.
- Missing canonical, title, description, or Article JSON-LD in output.

Warnings should not block publication unless the user requests strict mode:

- Title likely too long or too short.
- Description likely too long or too short.
- Primary keyword absent from the title or opening section.
- No internal links.
- No article-specific social image.
- Unusually long section without a subheading.

## 14. Voice contract

Articles should sound like an experienced technical collaborator, not a guru performing certainty.

Keep:

- Direct explanations.
- Specific tradeoffs.
- Dry or acidic humor when it clarifies the point.
- Concrete examples from real online-business work.
- Permission to say “it depends” followed by what it depends on.
- Clear boundaries between evidence, experience, and opinion.

Avoid:

- Secret formulas.
- Miraculous outcomes.
- Fake urgency.
- Invented authority signals.
- Treating Skool or any platform as a religion.
- Generic AI phrases such as “unlock,” “elevate,” or “revolutionize.”
- Turning every feature mention into a feature list.
- Calling Paulo “The Roaster” in the author byline.

Default author display name: `Paulo Costa`.

## 15. Image policy

- Reuse the default social image when a custom image adds little value.
- Generate or add an article image only when the prompt requests it or the concept benefits materially from a visual.
- Prefer WebP or AVIF for article media when browser support and the build path are confirmed.
- Preserve source files when future resizing may be needed.
- Store blog media under `src/assets/blog/`.
- Record accurate width and height.
- Require useful alt text for informative images; use empty alt text only for genuinely decorative images.
- Do not put important article information only inside an image.

## 16. GitHub Actions deployment

The workflow should:

1. Trigger on pushes to `main` and manual dispatch.
2. Check out the repository.
3. Set up the pinned supported Node.js version.
4. Run `npm ci`.
5. Run `npm run check`.
6. Upload `_site/` with the official GitHub Pages artifact action.
7. Deploy with the official GitHub Pages deployment action.

Pull requests should build and validate without deploying to production.

Use dependency caching through the Node setup action. Do not commit `_site/` or `node_modules/`.

## 17. Optional comments extension

Yes, this architecture supports comments. Eleventy generates the article page, and the article layout can mount a comment provider after the article without changing the Markdown content model.

Static GitHub Pages cannot store comments by itself. Comments therefore require one of these approaches:

### Option A: continue the conversation in Skool

Recommended as the first approach for this specific business:

- Add a contextual CTA after the article inviting readers to discuss it in Guruless Business Builders.
- Keep the public blog fast and free of comment scripts.
- Keep the conversation where the community and moderation already exist.
- Avoid splitting engagement between the blog, GitHub, and Skool.

### Option B: Giscus with GitHub Discussions

Best technical fit when the expected commenters already use GitHub:

- No new database.
- Comments and reactions are stored in GitHub Discussions.
- Moderation happens through GitHub.
- Map discussions to the stable article pathname, not the article title.
- Load the widget after the article content so it does not delay the primary page.
- Match the dark site theme.

Important limitation: visitors must authorize Giscus through GitHub to comment. That is meaningful friction for a general online-business audience.

### Option C: general-audience hosted or serverless comments

Use this only if public comments become a proven requirement and GitHub authentication is unacceptable. This adds operational work:

- A hosted comment provider or a serverless API and storage.
- Spam protection and rate limiting.
- Moderation tools.
- Privacy-policy and data-retention updates.
- Abuse reporting and deletion procedures.
- Potential recurring cost.

### Future-proofing to include during the Eleventy migration

- Add an empty `_includes/partials/comments.njk` extension point to `post.njk`.
- Add `site.comments.enabled: false` and `site.comments.provider: null` to global data.
- Allow an optional per-article `comments` boolean.
- Default comments to disabled until a provider is deliberately selected.
- Do not make comments part of the article's canonical content or structured data.
- Do not require JavaScript for the article itself to render or be indexed.

Enabling comments later should require only global configuration, the provider partial, privacy copy, and styling. It must not require migrating existing posts.

Reference: <https://github.com/giscus/giscus>

## 18. Acceptance criteria

The implementation is complete when:

- The landing page is visually equivalent to the current site at agreed desktop and mobile widths.
- Existing public URLs continue to work.
- `/blog/` lists published articles newest first.
- A sample article renders at `/blog/<slug>/`.
- Drafts do not appear in production output.
- Article metadata, canonical URLs, structured data, sitemap, and RSS are generated automatically.
- The sitemap includes the landing page, blog index, and published articles only.
- Pages CMS can create and edit an article in `src/posts/`.
- A Pages CMS save creates a Git commit.
- A push to `main` triggers a successful GitHub Pages deployment.
- `npm run check` succeeds locally and in CI.
- The agent can publish a content-only article by reading only `docs/ARTICLE_WORKFLOW.md`, site data, and limited related content.
- The full recurring workflow is documented with one minimal prompt example.

Comments are not required for the initial acceptance criteria. If they are enabled later, add separate tests for provider loading, pathname mapping, theme, mobile layout, moderation, consent/privacy behavior, and failure without JavaScript.

## 19. Rollback plan

- Record the final static-site commit before switching GitHub Pages to Actions.
- Keep the deployment workflow change in its own commit.
- If the build deployment fails, restore branch/root publishing and point it at the last working static commit.
- Do not delete the original static files until Eleventy output has passed visual and SEO parity checks.

## 20. Implementation order

Use separate commits for reviewable progress:

1. `Add Eleventy build without changing the rendered site`
2. `Add blog templates and sample article`
3. `Generate blog SEO metadata sitemap and feed`
4. `Add article validation and publishing workflow`
5. `Configure Pages CMS article editing`
6. `Deploy Eleventy site through GitHub Actions`

Do not combine the migration, CMS setup, and deployment-source switch into one irreversible step.

## 21. References

- Eleventy documentation: <https://www.11ty.dev/docs/>
- Eleventy data cascade: <https://www.11ty.dev/docs/data-cascade/>
- Eleventy permalinks: <https://www.11ty.dev/docs/permalinks/>
- Pages CMS configuration: <https://pagescms.org/docs/configuration/>
- Pages CMS agent reference: <https://pagescms.org/docs/reference/>
- Pages CMS publishing behavior: <https://pagescms.org/docs/how-it-works/>
- GitHub Pages publishing sources: <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>
- Google developer SEO guide: <https://developers.google.com/search/docs/fundamentals/get-started-developers>
- Giscus comments: <https://github.com/giscus/giscus>

## 22. Revisit instruction

When implementation is requested, start with:

```text
Implement Phase A and Phase B from BLOG_IMPLEMENTATION_PLAN.md. Preserve the current live design and stop after Eleventy produces a visually equivalent static build. Do not add Pages CMS or switch the GitHub Pages deployment source yet.
```

After the one-time implementation is complete, routine article prompts should use the shorter forms in section 11 and should not require this plan to be loaded again.
