source "https://rubygems.org"

# Jekyll 4 runs on current Ruby versions. The site is deployed by
# .github/workflows/pages.yml, which builds it with this same Gemfile,
# so local builds and the published site use the same Jekyll version.
#
# Local preview:
#   bundle install
#   bundle exec jekyll serve
gem "jekyll", "~> 4.4"

# Plugins go here, e.g.:
# group :jekyll_plugins do
#   gem "jekyll-sitemap"
# end

# Windows has no zoneinfo files of its own
platforms :windows do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
