# Two Minute Spates Blog

Personal blog built with Jekyll and the Hyde theme. Visit at [blog.jonathanrwallace.com](https://blog.jonathanrwallace.com).

## Setup

Requires Ruby 4.0. The version the deploy uses is set in `.github/workflows/pages.yml`; with rbenv, run `rbenv local 4.0.10`.

1. Install dependencies:
``` bash
    bundle install
```

2. Run the development server:
```bash
bundle exec jekyll serve
```

The site will be available at `http://localhost:4000`

## Creating New Posts

1. Create a new post in the `_posts` directory with the format:
```bash
YEAR-MONTH-DAY-title.markdown
```

For example:
```bash
2024-01-15-my-new-post.markdown
```

2. Add the front matter to your post:
```
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD HH:MM:SS -0500
categories: [optional-categories]
---

Your post content here...

<!-- more -->

Rest of your post...
```

The `<!-- more -->` tag determines what shows on the home page as an excerpt.

## Development

- Posts are in `_posts/`
- Pages are in the root directory (e.g., `about.html`, `archive.html`)
- Layouts are in `_layouts/`
- Includes (reusable components) are in `_includes/`
- CSS is in `public/css/`

## Theme

Using the Hyde theme (`remote_theme: poole/hyde@v2.1.0`, pinned so upstream changes can't alter the site) with customizations:
- Blue color scheme (`theme-base-0d`)
- Custom sidebar styling
- Modified layout for posts and pages
- PT Sans and Abril Fatface self-hosted in `public/fonts/` (SIL OFL), loaded by `public/css/fonts.css`
- Titles, descriptions, Open Graph and Twitter card tags from jekyll-seo-tag (`{% seo %}` in `_includes/head.html`)

## Deployment

Pushing to `main` runs `.github/workflows/pages.yml`, which builds the site from this repo's `Gemfile` (Ruby 4, Jekyll 3.10), checks HTML and internal links, and deploys to GitHub Pages. A broken build or link stops the deploy. Pull requests get the build and check without deploying. Settings > Pages > Source must be "GitHub Actions"; the custom domain is set there too.

Dead external links in old posts point at Wayback Machine snapshots from around the post's date.

The `github-pages` gem can't install on Ruby 4, so the `Gemfile` lists Jekyll 3.10 and the plugins GitHub Pages' old builder turned on (including `jekyll-gist`, which posts use). `_config.yml` sets `timezone: UTC` because post URLs depend on it and the site was historically built in UTC.

The Atom feed is served at `/atom.xml`, the URL used since the Octopress days, through jekyll-feed's `feed.path` setting.

## Local Development Commands

### Start the development server
``` bash
bundle exec jekyll serve
```

### Start with drafts enabled
``` bash
bundle exec jekyll serve --drafts
```

### Build the site
``` bash
bundle exec jekyll build
```

### Check the built site (HTML and internal links; CI runs the same check)
``` bash
bundle exec jekyll build && bundle exec htmlproofer ./_site --disable-external --no-enforce-https
```

### Create a new post or draft (replace TITLE; uses jekyll-compose)
``` bash
bundle exec jekyll post "TITLE"
bundle exec jekyll draft "TITLE"
bundle exec jekyll publish _drafts/title.md
```

## Writing Tips

1. Use front matter for post metadata:
```yaml
---
layout: post
title: "Your Title"
date: YYYY-MM-DD HH:MM:SS -0500
categories: [category1, category2]
tags: [tag1, tag2]
---
```

2. Add images:
```markdown
![Alt text](/path/to/image.jpg)
```

3. Add code blocks:
````markdown
```ruby
def hello
  puts "Hello, World!"
end
```
````

4. Add links:
```markdown
[Link text](URL)
```

## Directory Structure

```
.
├── _config.yml
├── _includes/
├── _layouts/
├── _posts/
├── public/
│   └── css/
├── index.html
├── about.html
├── archive.html
└── README.md
```

## Configuration

Main configuration is in `_config.yml`. Key settings:
- Site title and description
- Theme settings
- Build settings
- Plugin configuration

## License

Content is copyrighted by Jonathan R Wallace. Theme is MIT licensed.