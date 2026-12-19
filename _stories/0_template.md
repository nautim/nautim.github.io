---
# Copy this file to add a story. Set `published: true` (or delete the line) to show it.
published: false
layout: page
title: "Story title"
description: "One or two sentences that make someone want to click."
date: 2026-01-01
category: Data Journalism        # must be one of display_categories in _pages/stories.md
outlet:                          # e.g. "Der Standard", "personal blog", "Observable"
tags: [mobility, climate]
img: assets/stories/my_story/cover.png   # optional cover image (landscape works best)
redirect:                        # optional: link straight to the external story instead of a page here
---

Write the story here (text, images, embedded charts) if it lives on this site.
Leave the body empty and fill `redirect` if it is published elsewhere.

Files for a story (figures, interactive HTML charts) go in `assets/stories/<story_name>/`.
Link them like this:

    <figure class="story-figure">
    <img class="img-fluid" src="{{ '/assets/stories/my_story/figure.png' | relative_url }}" alt="..."/>
    <figcaption><sub><b>Figure 1.</b> Caption.</sub></figcaption>
    </figure>

For an interactive chart saved as a self-contained HTML file, use
`<object data="{{ '/assets/stories/my_story/chart.html' | relative_url }}" type="text/html" style="width:100%; aspect-ratio:760/680; border:0">`
with a static `<img>` inside as a fallback (see `_stories/europe_borders.md`).
