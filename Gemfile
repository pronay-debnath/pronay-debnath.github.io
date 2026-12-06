source "https://rubygems.org"

gem "jekyll", "~> 4.4"
gem "webrick", "~> 1.8"   # needed to run the local server on Ruby 3+

# Windows helpers (ignored on Mac/Linux and on GitHub)
install_if -> { RUBY_PLATFORM =~ %r!mingw|mswin|java! } do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
