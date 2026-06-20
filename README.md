# Miso Hungry — WordPress Site Build

A fictional miso shop website built in WordPress to practice and demonstrate block-based theme development with the Gutenberg editor.

![preview](images/project_miso.gif)

## Overview

Built locally using **Local by WP Engine**, this is a single-page site for a fictional Miso shop, "Miso Hungry." The project focuses on customizing a block theme (Twenty Twenty-Five) using the Site Editor — building out a custom homepage layout, a styled header with anchor-link navigation, and themed sections — rather than relying on a page builder plugin.

## Stack

- **WordPress 7.0** (block editor / Site Editor)
- **Theme:** Twenty Twenty-Five (customized via Site Editor, no child theme)
- **Environment:** Local by WP Engine (nginx, PHP 8.2, MySQL 8.0)

## What was built

- Custom homepage template combining a hero section, a styled three-item menu grid, an about section, and a contact section, all on one scrollable page
- Customized site header with in-page anchor navigation (Home / Menu / About / Contact), so the nav links jump to sections rather than separate pages
- Custom color palette and typography applied through the Site Editor's global styles
- Original section copy and a mocked-up menu (dish names, descriptions, pricing)

## Structure

```
content/
  homepage-template.html   — Raw Gutenberg block markup for the homepage template
images/
  homepage-hero.png         — Screenshot of the hero section
  homepage-menu.png         — Screenshot of the menu section
  homepage-full.png         — Full-page screenshot
```

The `content/homepage-template.html` file contains the actual block markup exported from the site — this is the real "source code" behind the homepage, written through WordPress's block editor (not a static HTML file).

## Notes

This is a local development project built for portfolio purposes and is not deployed live, since WordPress requires PHP/MySQL hosting that isn't compatible with static hosting like GitHub Pages.
