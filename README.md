# Córdoba BSD

Website of the BSD user group of Córdoba, Argentina: <https://cordobabsd.org>

We are an independent, open community of people who use or want to learn FreeBSD and the other BSD systems. No previous experience needed.

**En español:** somos el grupo de usuarios BSD de Córdoba, Argentina. Es abierto y no hace falta experiencia previa. Si usás BSD o querés aprender, sumate.

## Contact

Organized by Daniel Tinivella: <dtinivella@gmail.com>

## Run locally

The site is built with [Jekyll](https://jekyllrb.com/). You need Ruby and Bundler.

```
bundle install
```

```
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>. Restart the server after changing `_config.yml`.

## Edit

- Telegram, Slack and email: `_config.yml`
- Texts in both languages: `_data/i18n.yml`
- Menu and footer links: `_data/resources.yml`
- FreeBSD version shown on the home page: `_data/freebsd.yml`
- Events: `_data/events.yml`
- News: `_posts/`, one file per language, named `YYYY-MM-DD-title.md`:

```
---
layout: post
lang: es
title: Primera juntada
---
Text of the post.
```

## Contribute

Corrections, news and events are welcome: open an issue or a pull request, or write to us.

## Legal

Released under the [BSD 2-Clause License](LICENSE).

FreeBSD® is a registered trademark of The FreeBSD Foundation. This is an independent local community, not affiliated with the Foundation or the BSD projects.
