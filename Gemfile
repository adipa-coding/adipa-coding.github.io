source "https://rubygems.org"

# Clean Jekyll setup compatible with GitHub Pages (no remote-theme needed)
gem "jekyll", "~> 3.10.0"
gem "kramdown-parser-gfm"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
  gem "jekyll-seo-tag", "~> 2.8"
end

# Required on Ruby 3.0+ to run `bundle exec jekyll serve` locally
gem "webrick", "~> 1.8"

# Windows helpers (avoids file-watching / timezone issues on Windows)
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo"
  gem "tzinfo-data"
end
