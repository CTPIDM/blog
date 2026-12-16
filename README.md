# blog.github.io

CTPIDM Founder Blog site

The public founder blog of CTPIDM, built with Jekyll and wrapped in the
CTPIDM site masthead, nav, left/right rails, footer and themes. Header, footer and
stylesheet are copied from the main site source by
`founder-blogs/build_blogs.py`; the theme bridge shares the main site's
saved theme (same origin).

Live site: https://ctpidm.github.io/blog/

CTPIDM is part of the CTPVerse, a network of sites built around Conscious
Translational Physics (CTP).

Part of the CTPVerse: https://ctpverse.github.io/

## Posting

Add a markdown file to `_posts/` named `YYYY-MM-DD-title.md` with front matter:

    ---
    layout: post
    title: Post title
    ---

Commit to `main`; GitHub Pages rebuilds and the post goes live. No blog login —
posting is controlled by GitHub repo access.
