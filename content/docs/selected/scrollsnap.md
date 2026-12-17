---
isPage: true
draft: false
title: Scrollsnap
description: Selected grid turning into a horizontal scroll-snap carousel below a breakpoint.
icon: move-horizontal
hero:
  surtitle: Block selected
  title: Layout scrollsnap
  text: Selected grid turning into a horizontal scroll-snap carousel below a breakpoint.
  ctas:
    - text: Documentation
      url: https://www.hugolify.io/docs/blocks/selected/
      blank: true
    - text: Page code on Github
      url: https://raw.githubusercontent.com/Hugolify/hugolify-example-blocks/refs/heads/main/content/docs/selected/scrollsnap.md
      blank: true
      link: true
  ui:
    align: center
    theme: light
blocks:
  - type: selected
    ui:
      scrollsnap: md
      grid: container
    section: posts
    source: taxonomies
    categories: [lorem-ipsum]
    limit: 8
    heading:
      surtitle: Grid container / Posts / Breakpoint md (shorthand)
      text: "Editable in the CMS with the « Horizontal scroll » select, which writes the breakpoint alone: `ui.scrollsnap: md`."

  - type: selected
    ui:
      scrollsnap: all
      grid: container
    section: posts
    source: taxonomies
    categories: [lorem-ipsum]
    limit: 8
    heading:
      surtitle: Grid container / Posts / Breakpoint all (shorthand)
      text: "Editable in the CMS with the « Horizontal scroll » select, which writes the breakpoint alone (`ui.scrollsnap: all`)."
---
