# gozba

## Project
Ruby/Jekyll site using Bundler. Lock file: `Gemfile.lock`. Default branch: `master`.
Uses `github-pages` gem which pins many transitive dependencies.

## Security patching (last patched: 2026-12-24)
- `nokogiri` is a **direct** dependency in Gemfile (was `~> 1.18.3`, updated to `~> 1.19`)
- `faraday` is **transitive** (via github-pages -> jekyll-github-metadata -> octokit -> sawyer)
- `rubyzip` is **transitive** via `jekyll-remote-theme`, whose exact version is pinned by `github-pages`.
  github-pages 232 (remote-theme 0.4.3) capped rubyzip below 3.0; github-pages 233 (remote-theme 0.6.2) allows 3.x.
- Use `bundle update --conservative <gems>`: a plain update can jump `json` to a new major (3.x) that no alert needs.
- The lockfile is dev-only: GitHub Pages builds the live site with its own gem set, not this `Gemfile.lock`.

### How to patch future vulnerabilities
```bash
bundle audit                           # check for vulnerabilities (install bundler-audit gem first)
# For direct deps: edit version constraint in Gemfile, then:
bundle update <gem-name>
# For transitive deps:
bundle update <gem-name>               # update specific gem
bundle update                          # update all gems if needed
bundle exec jekyll build --safe        # verify site still builds
```

### Caveats
- The `github-pages` gem tightly constrains many sub-dependencies. If `bundle update` fails due to version conflicts, check if `github-pages` has a newer release that allows the patched version.
- If `github-pages` blocks an update, you can add the gem directly to `Gemfile` with `>=` constraint to override, but test carefully.
