# frozen_string_literal: true

source 'https://rubygems.org'

# The github-pages gem can't install on Ruby 4: every release, through 233,
# needs commonmarker 0.x, which declares Ruby < 4.0. The site is built and
# deployed by .github/workflows/pages.yml from this Gemfile, on Jekyll 3.10
# (the line GitHub Pages' own builder used) with this site's plugins.
gem 'jekyll', '~> 3.10'
gem 'kramdown-parser-gfm'

group :jekyll_plugins do
  gem 'jekyll-feed'
  gem 'jekyll-paginate'
  gem 'jekyll-remote-theme'
  gem 'jekyll-sitemap'
  gem 'jekyll-seo-tag'
  gem 'jekyll-compose'

  # GitHub Pages turns these on for every site; the github-pages gem used to
  # pull them in. Posts use {% gist %}, and _config.yml asks for metadata.
  gem 'jekyll-default-layout'
  gem 'jekyll-gist'
  gem 'jekyll-github-metadata'
  gem 'jekyll-optional-front-matter'
  gem 'jekyll-readme-index'
  gem 'jekyll-relative-links'
  gem 'jekyll-titles-from-headings'
end

# Lets jekyll-github-metadata retry GitHub API calls
gem 'faraday-retry'

# No longer default gems in Ruby 3.4+/4.0
gem 'base64'
gem 'bigdecimal'
gem 'csv'
gem 'logger'
gem 'ostruct'
gem 'webrick', '~> 1.7'

# Windows and JRuby does not include zoneinfo files
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem 'tzinfo', '>= 1', '< 3'
  gem 'tzinfo-data'
end

# Performance-booster for watching directories on Windows
gem 'wdm', '~> 0.1', platforms: %i[mingw x64_mingw mswin]

# Link and HTML checks on the built site (see .github/workflows/pages.yml)
group :test do
  gem 'html-proofer', '~> 5.0'
end
