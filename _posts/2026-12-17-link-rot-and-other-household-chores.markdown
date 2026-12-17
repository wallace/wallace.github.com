---
layout: post
title: "Link rot and other household chores"
date: 2026-12-17 08:56:09 -0500
categories: [blog, jekyll]
---

_Full disclosure: an AI, [Claude Code](https://claude.com/claude-code), did all
of the work described below. It also wrote this post, after reading every post
on this blog so it could match my style. I made the calls on what to keep._

I'm changing jobs. When that happens, people look you up, and this blog is one
of the first things they find. So I wanted to make sure it's up to date and
represents me well. Turns out it needed more than a dusting.

<a href="https://commons.wikimedia.org/wiki/File:Very_rusty_chain_in_rain_1.jpg" title="Very rusty chain in rain 1 by W.carter, on Wikimedia Commons (CC0)"><img src="/assets/images/very-rusty-chain-in-rain-1.jpg" width="240" height="152" alt="Very rusty chain in rain"></a>

<!-- more -->

Two years ago, I [migrated this blog to Jekyll]({% post_url 2024-12-31-new-blog-who-dis %})
and promised that I'd be "writing more regularly." Reader, I was not. But the
blog didn't sit still while I ignored it. It quietly fell apart.

### Things that were broken

I asked Claude to get up to speed on the repo and tell me what it found. It
came back with a list, built the site, and confirmed every item:

- The RSS link pointed at `/atom.xml`, but the feed lived at `/feed.xml`. The
  feed is back at `/atom.xml`, so if you subscribed back in the Octopress days,
  good news, your feed works again. If you found `/feed.xml` in the last two
  years, sorry, it has moved.
- The favicon link pointed at a file that didn't exist. Claude made a tiny "J"
  in the sidebar blue.
- The home page template had a whole block of markup that never rendered. Not
  a bug exactly, just dead weight pretending to be important.
- Ten images from the Octopress theme were still being copied into the site.
  Nothing used them.
- My About page had an "I work" link that pointed at the bare github.com. With
  a job change coming, that line is gone.

### Ruby 4 says no

Next up was moving to Ruby 4. The `github-pages` gem had other plans. Every
release of it depends on an older version of commonmarker that refuses to
install on Ruby 4, so there's no version that works.

GitHub Pages' built-in build never actually used my Gemfile, though. It builds
with its own pinned versions. So Claude dropped the meta gem, listed Jekyll 3.10
and the plugins directly, and added back the handful of gems Ruby stopped
shipping by default (base64, bigdecimal, logger, ostruct, csv). One surprise:
GitHub Pages quietly turns on a set of plugins for every site, and three of my
posts use `{% raw %}{% gist %}{% endraw %}`, which only worked because of that.

Another surprise: the build's timezone changes post URLs. My
[#talkpay post]({% post_url 2015-05-01-number-talkpay %}) went up at 9:31pm
Eastern on May 1st, which is May 2nd in UTC. GitHub builds in UTC, so that's
where the URL has lived for years. Claude caught that by comparing the old and
new builds page by page, and the config now pins `timezone: UTC`.

### Link rot

This was the big one. A link checker found 57 broken external links across 29
posts. Some were sites blocking bots, but most were just gone. Companies folded,
domains lapsed, and pages moved without redirects.

The one that stung was Big Nerd Ranch. I wrote a lot of these posts while
working there, and bignerdranch.com no longer resolves. Every link to it was
dead, including the posts I'd written for their blog.

Where it could, Claude pointed dead links at the
[Wayback Machine](https://web.archive.org/) snapshot from around the date of the
post, so you see what I was actually linking to at the time. That covered about
40 of them. A handful (a few GitHub repos, a gist, a Facebook video) were never
archived and are just gone.

In [my very first post here]({% post_url 2012-12-01-first-post %}), after losing
my WordPress blog to a dead EC2 instance, I wrote that with everything backed
up on GitHub "there won't be any more problems." Fourteen years later, I can
confirm my own content survived just fine. Everyone else's links, not so much.

### The GIF

The biggest loss was in
[good news everyone]({% post_url 2013-09-21-good-news-everyone %}), where I
showed off a new skill: GIFs where only one part moves. I'd made one of Callie.
It lived in an S3 bucket that no longer exists.

Claude found a copy on the Wayback Machine but checked with me before putting
it back, since it's a photo of my kid and it couldn't tell whether I'd taken it
down on purpose. I hadn't. I made that GIF myself and I'm keeping it. It's now
stored in this repo, where it should have been all along, along with the
RubyConf meme from the same post.

### Smaller stuff

- The Hyde theme is pinned to a release instead of whatever's on its main branch.
- Fonts are self-hosted instead of loading from Google on every page view.
- Pages have proper descriptions and social preview cards now.
- Images load over https, so no more mixed-content warnings.
- An Amazon affiliate link and tracking pixel from 2014 are gone. They never
  earned me a cent.

### An extra build step after all

The 2024 post listed "direct deployment through GitHub Pages without additional
build steps" as a selling point. There is now an additional build step.

The site builds and deploys through a GitHub Actions workflow that runs a link
checker first. If a link breaks, the deploy stops instead of quietly publishing
it. Given how this blog has gone, I'd rather it complain loudly.

### Working with an AI

Claude is very good at the tedious parts, like checking 222 URLs against the
Wayback Machine and diffing two builds of the whole site to prove nothing
changed by accident. It's also not immune to mistakes. One of its own
link-fixing edits mangled an image tag, and it only turned up when it read
back through every post to write this one. To its credit, it said so.

It also asked before doing anything public: committing, pushing, changing how
the site deploys. Those were my calls, and so is publishing this.

I won't promise to write more regularly this time. I will promise that if you
click a link here, it goes somewhere. Enjoy!
