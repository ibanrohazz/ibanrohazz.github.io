# Ivan Rojas - Portfolio

## Table of contents

- [Live Portfolio](https://ibanrohazz.github.io/)
- [About](#about)
- [Development (Jekyll)](#development-jekyll)
- [Testing](#testing)
- [Deployment](#deployment)

## About

This portfolio is built with [Jekyll](https://jekyllrb.com/) to highlight projects I've completed as a Software Engineer and share new projects and ideas that I'm pursuing.

Special Thanks to:

- [AJ Barea](https://github.com/ajbarea/portfolio)
- [Md Rathik](https://github.com/mdrathik/nuxtjs-tailwind-blog)

For providing the inspiration and guidance to create this portfolio.

## Development (Jekyll)

### Prerequisites

- Ruby 3.1+ (on Windows, install via [RubyInstaller+Devkit](https://rubyinstaller.org/))
- Bundler (`gem install bundler`)

### 1. Install dependencies

```bash
bundle install
```

### 2. Run local development server with live reload

```bash
bundle exec jekyll serve --livereload
# or
bundle exec rake serve
```

The site will be available at `http://127.0.0.1:4000/`.

### 3. Build for production

```bash
JEKYLL_ENV=production bundle exec jekyll build
# or
bundle exec rake build
```

Output is generated in `_site/`.

## Testing

The test suite builds the site with strict front matter validation and validates every generated HTML page, internal link, image `alt` attribute, and required asset using Nokogiri:

```bash
bundle exec rake test
```

## Deployment

Pushes to `main` automatically run the GitHub Actions workflow in [.github/workflows/jekyll.yml](.github/workflows/jekyll.yml), which builds the site, runs `bundle exec rake test`, and deploys `_site/` to GitHub Pages. Pull requests targeting `main` run the build and test checks without deploying.
