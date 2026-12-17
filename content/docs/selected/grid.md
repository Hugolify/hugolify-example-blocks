---
isPage: true
draft: false
title: Grid
description: Selected items in a grid, with grid sizes, offsets, themes and show more.
icon: layout-grid
hero:
  surtitle: Block selected
  title: Layout grid
  text: Selected items in a grid, with grid sizes, offsets, themes and show more.
  ctas:
    - text: Documentation
      url: https://www.hugolify.io/docs/blocks/selected/
      blank: true
    - text: Page code on Github
      url: https://raw.githubusercontent.com/Hugolify/hugolify-example-blocks/refs/heads/main/content/docs/selected/grid.md
      blank: true
      link: true
  ui:
    align: center
    theme: light
blocks:
  - type: selected
    ui:
      grid: container
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Source taxonomies

  - type: selected
    ui:
      grid: container
      theme: highlight
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Source taxonomies / Theme highlight

  - type: selected
    ui:
      grid: large
      offset: center
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid large / Offset center / Posts / Source taxonomies

  - type: selected
    ui:
      grid: medium
      offset: center
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid medium / Offset center / Posts / Source taxonomies

  - type: selected
    ui:
      grid: small
      offset: center
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    limit: 4
    show_more: true
    heading:
      surtitle: Grid small / Offset center / Posts / Source taxonomies / Limit 4 / With show more
---
