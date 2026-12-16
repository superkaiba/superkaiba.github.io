# Thomas Jiralerspong’s website

Personal research website at https://thomas.jiralerspong.com/, hosted on GitHub Pages.

## Editing

### Blog and newsletter

New essays are published on Thomas's existing Substack publication. The active
publication URL is in `data/blog-publication.json`. The website's Blog link and
Latest posts cards lead there. `/blog/` preserves the older website archive,
and existing article URLs and `/blog/feed.xml` stay available. Do not generate
new full-text website copies as part of this integration.

`python3 scripts/build_blog.py` reads the public newsletter RSS feed and updates
the two latest homepage previews, subscription links, and archive notices.
It never publishes posts or sends email. Use `--offline` for a local preview.
Only titles, descriptions, dates, and cover URLs are retained from the feed.
If the feed is unavailable, the build uses the newer of its successful cache
and the checked-in public previews. The builder saves current previews in
`data/blog-publication.json`; commit that file with the generated HTML when
refreshing locally.

GitHub Pages attempts to refresh these previews on each deployment and every six hours.
The deployment workflow can also be run manually. Its cache retains successful
previews across builds. Change `publication_url` to the custom domain only once
Substack verifies the domain and HTTPS works. `planned_custom_domain` is a setup
note and is never used as a live link.

The custom domain `https://blog.thomas.jiralerspong.com` is active. On
November 19, 2026, the GitHub-hosted deployment successfully fetched all three
public newsletter previews through it. This resolved the HTTP 403 seen with
the original Substack feed on November 1. Scheduled refreshes now work, and
the saved previews remain the fallback for feed outages. Verify future refreshes
by checking for `Loaded ... public newsletter previews` in the workflow log.

Check feed handling and archive preservation with:

```sh
python3 -m unittest discover -s scripts -p test_build_blog.py
```

The deployed pages are static HTML. The project catalogue is generated from Markdown; the other pages can be edited directly.

- `index.html`: introduction, news, research, mentored projects, mentees, and testimonials. The five newest papers in each project section are visible; native `<details>` elements expand any remaining papers.
- `publications.html`, `mentorship.html`, `testimonials.html`, and `top5s.html`: standalone pages with the same sidebar.
- `css/style.css`: responsive layout and light/dark styles.
- `js/script.js`: theme preference, mobile contents menu, active-section tracking, and links that reveal collapsed content.
- `js/link-previews.js` and `css/link-previews.css`: hover and keyboard-focus cards for links inside blog post bodies only.
- `scripts/build_link_previews.py`: builds public link metadata and thumbnails in `assets/link-previews/`. It reads rendered public HTML, never local drafts or notes.
- `assets/images/`: portrait, project figures, and film/TV covers.
- `assets/docs/cv.pdf` and `assets/docs/resume.pdf`: academic CV and one-page resume.
- `content/projects/*.md`: editable project proposals, compatible with Obsidian.
- `scripts/build_projects.py`: generates the catalogue at `projects/`. GitHub Actions runs this automatically before every deployment.

Edit the HTML directly and keep sidebar labels, shared profile links, and repeated content consistent across pages. The retained `data/cv-data.json`, `js/about-renderer.js`, and `js/cv-renderer.js` belong to the earlier dynamic layout; the current pages do not load them.

Keep paper cards compact: two short summary bullets, usually 20–30 words total, covering the question and main finding with essential qualifications. Keep the summaries and image captions consistent across the homepage, publications, and mentorship pages.

Use descriptive, visibly underlined links. Sidebar headings are stronger than navigation items, and mentorship subsections are indented under Mentorship. Keep CV and resume links identically styled.

## Local preview and checks

### Project catalogue

Keep shared project URLs accessible by link. The generator adds `noindex` to every HTML page under `/projects/`, including redirects. Allow Googlebot and Bingbot to crawl these pages so they can read that instruction. Keep the separate `OAI-SearchBot` exclusion for project paths and preserve the existing restriction on `/unlisted/` in both groups. The Pages upload excludes project Markdown sources and generated notes. The repository and its history are public, so keep confidential work elsewhere.

The dedicated table of contents is https://thomas.jiralerspong.com/projects/contents/. It lists published project titles by status, with links to their standalone pages. Individual pages and the full catalogue link to it. The `contents` filename is reserved for this generated page.

The permanent URL is https://thomas.jiralerspong.com/projects/. All proposals appear directly on that page, with a scrolling table of contents matching the main site's navigation. The sections are In Progress, Fleshed Out, Draft (slop), Completed, and Archived, in that order. Fleshed Out holds worked-out proposals; Draft (slop) holds rough seeds and quick AI-expanded ideas that have not been worked through yet. The old `#not-started` link lands on Draft (slop). Both the catalogue and contents pages open with a bar of links to each section and a Collapse all / Expand all button; each section is a native disclosure (Archived starts collapsed), and links into a section open it. Each page remembers which sections a visitor left open (browser localStorage), so they stay that way on return. Each project also has a standalone page based on its filename, such as https://thomas.jiralerspong.com/projects/self-reflection/. Catalogue titles open these pages. Existing section links such as https://thomas.jiralerspong.com/projects/#self-reflection still work.

Standalone pages include the same Markdown content, a project-specific title and canonical URL, and navigation back to the catalogue. Links to related projects open their standalone pages. Both views are generated together from the same source, including native math and publication status.

Edit the Markdown files in `content/projects/` to change proposals or statuses. Keep filenames stable to preserve shared links. New files need `title`, `status`, and `order` in their YAML frontmatter. Supported statuses are exactly `In progress`, `Fleshed out`, `Draft (slop)`, `Completed`, and `Archived`. The numeric `order` controls ordering within a status section. Unknown statuses fail the build rather than silently hiding a project.

Set `published: false` to retain a project in this source list while removing it from the website catalogue and its generated project pages. Omit the field or set `published: true` to publish it again.

Set `math: true` to enable LaTeX equations in a proposal. Use `$...$` for inline math and `$$...$$` for display equations. The build converts these to native MathML, so readers do not need a JavaScript math renderer. Wide equations scroll within their container on phones. Math is opt-in so ordinary dollar signs in other proposals keep their meaning.

Proposals should briefly explain relevant prior work with inline links, explain what would be useful to investigate, and list initial directions as bullets. Describe Thomas's existing findings in the first person, using “I have some results showing…” and preserving the supported scope of the result. An optional `aliases` list preserves older project names as catalogue hash anchors and redirects to the current standalone page when proposals are combined. Completed papers can use a retrospective summary and link to their follow-ups.

When referring to Affine Anticipation in proposal prose, link it as “My recent paper on linear context-answer relationships” and state the concrete finding: a learned linear map from the final context token's activation predicts the mean activation across answer tokens before generation. The completed project's title remains Affine Anticipation.

Rebuild locally with:

```bash
uv run scripts/build_projects.py
```

Or install the pinned dependencies from `scripts/projects-requirements.txt` and run the script with Python. Pushing to `master` rebuilds the catalogue and deploys the same URL automatically. Obsidian can edit these files directly; syncing another device's vault remains a separate setup step.

The source of truth is `content/projects/`; avoid editing the generated HTML in `projects/`. Private mentee records, source-document snapshots, and message drafts stay in the separate research workspace.

### Blog link previews

Hover over a link inside a blog post, or focus it with the keyboard, to see its destination title, description, and image when available. Previews are disabled on the homepage, blog archive, research pages, project catalogue, sidebars, and navigation. Blog links to internal sections preview the destination’s specific content. Escape dismisses a card. Moving onto the card keeps it open, and normal clicks and touch navigation are unchanged. Cards inherit the current light/dark theme.

Readers fetch only this site's static preview index and images. They do not contact an external preview service or the linked websites on hover. The build fetches public metadata without cookies or credentials, with bounded responses, validated public IP addresses, and raster-only thumbnails. Destinations that block previews fall back to their link label and address.

GitHub Actions rebuilds the preview index after the project catalogue, reusing cached external metadata. New external links are fetched automatically. To refresh existing external previews locally:

```bash
python3 -m pip install -r scripts/link-preview-requirements.txt
PYTHONDONTWRITEBYTECODE=1 python3 scripts/build_link_previews.py --refresh
```

Use `--offline` to update internal cards without network requests. Keep the preview script and stylesheet only on individual blog post templates, including the blog generator in the private publishing workspace. The script also restricts its listeners to `article.blog-body`. `data-no-preview` opts a link out.

### Preview the website

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/. Check desktop and phone widths, section jumps, disclosure controls, the mobile menu, both color themes, and the two PDFs. Keep temporary screenshots and preview snapshots outside this repository.

When changing CSS, JavaScript, or PDFs, update their URL version parameters on all pages so returning visitors receive the new files.

## CV and resume sources

The `overleaf-resume/` submodule contains the LaTeX sources. The active documents are `academic.tex` and `1_page_safety.tex`. After changing either source, recompile it and copy its PDF into `assets/docs/`. Push the submodule commit before publishing its updated reference in this repository.

## Deployment

Pushing `master` triggers `.github/workflows/deploy.yml`, which deploys this repository to the existing GitHub Pages site. Confirm that the workflow succeeds and verify https://thomas.jiralerspong.com/ after publishing. Keep preview URLs out of production. Preserve `noindex` on project pages and Draft Studio and keep the main site indexable.
