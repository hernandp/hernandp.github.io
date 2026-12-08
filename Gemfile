source "https://rubygems.org"

# Match the GitHub Pages Jekyll version without its unused Markdown parsers.
gem "jekyll", "~> 3.10.0"
gem "kramdown-parser-gfm"
gem "webrick"
# Jekyll 3's dependencies need these libraries on newer Ruby versions.
gem "base64"
gem "bigdecimal"

platforms :windows, :jruby do
  gem "tzinfo-data"
end

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.18.0"
  gem "jekyll-redirect-from", "~> 0.17.0"
end
