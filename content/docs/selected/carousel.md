---
isPage: true
draft: false
title: Carousel
description: Selected items in a carousel, with autoplay, arrows, pagination and responsive items per page.
icon: gallery-horizontal
hero:
  surtitle: Block selected
  title: Layout carousel
  text: Selected items in a carousel, with autoplay, arrows, pagination and responsive items per page.
  ctas:
    - text: Documentation
      url: https://www.hugolify.io/docs/blocks/selected/
      blank: true
    - text: Page code on Github
      url: https://raw.githubusercontent.com/Hugolify/hugolify-example-blocks/refs/heads/main/content/docs/selected/carousel.md
      blank: true
      link: true
  ui:
    align: center
    theme: light
blocks:
  - type: selected
    ui:
      layout: carousel
      grid: container
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Layout carousel

  - type: selected
    ui:
      layout: carousel
      grid: container
      carousel:
        params:
          autoplay: true
          gap: 3rem
          arrow: true
          pagination: true
          perPage: 2
        responsive:
          - breakpoints: 640
            params:
              arrows: false
              gap: 0
              perPage: 1
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Layout carousel / Autoplay / Per page 2 / Responsive 1 below 640px

  - type: selected
    ui:
      layout: carousel
      grid: container
      theme: accent
    section: posts
    source: taxonomies
    posts_categories: [lorem-ipsum]
    heading:
      surtitle: Grid container / Posts / Layout carousel / Theme accent
---
