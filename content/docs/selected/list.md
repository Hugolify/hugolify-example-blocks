---
isPage: true
draft: false
title: List
description: Selected items stacked as a list instead of a grid.
icon: list
hero:
  surtitle: Block selected
  title: Layout list
  text: Selected items stacked as a list instead of a grid.
  ctas:
    - text: Documentation
      url: https://www.hugolify.io/docs/blocks/selected/
      blank: true
    - text: Page code on Github
      url: https://raw.githubusercontent.com/Hugolify/hugolify-example-blocks/refs/heads/main/content/docs/selected/list.md
      blank: true
      link: true
  ui:
    align: center
    theme: light
blocks:
  - type: selected
    ui:
      layout: list
      grid: container
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Layout list
      title: Nunc sollicitudin semper sapien, at laoreet purus cursus ut.
      text: Duis nisl odio, blandit vel quam eget, blandit dapibus erat. Nullam
        pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum
        nibh erat, eget interdum nisi auctor eget.

  - type: selected
    ui:
      layout: list
      grid: large
      offset: center
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid large / Offset center / Posts / Layout list
      title: Nunc sollicitudin semper sapien, at laoreet purus cursus ut.
      text: Duis nisl odio, blandit vel quam eget, blandit dapibus erat. Nullam
        pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum
        nibh erat, eget interdum nisi auctor eget.

  - type: selected
    ui:
      layout: list
      grid: small
      offset: center
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    limit: 4
    show_more: true
    heading:
      surtitle: Grid small / Offset center / Posts / Layout list / Limit 4 / With show more
      title: Nunc sollicitudin semper.
      text: Duis nisl odio, blandit vel quam eget, blandit dapibus erat.

  - type: selected
    ui:
      layout: list
      grid: container
      theme: dark
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Layout list / Theme dark
      title: Nunc sollicitudin semper sapien, at laoreet purus cursus ut.
      text: Duis nisl odio, blandit vel quam eget, blandit dapibus erat. Nullam
        pretium eleifend lectus, at semper nulla egestas a. Praesent condimentum
        nibh erat, eget interdum nisi auctor eget.
---
