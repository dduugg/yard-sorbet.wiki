Using `v0.5.2` as an example:

- Update [version](https://github.com/dduugg/yard-sorbet/blob/main/lib/yard-sorbet/version.rb) and [changelog](https://github.com/dduugg/yard-sorbet/blob/main/CHANGELOG.md) with new version info, `bundle` to update `Gemfile.lock`, and commit with message "Prepare v0.5.2"

- Create tag v0.5.2 and build and push yard-sorbet-0.5.2.gem to rubygems.org:
```sh
bundle exec rake release
```

- Push package to github:
```sh
gem push --key github --host https://rubygems.pkg.github.com/dduugg pkg/yard-sorbet-0.5.2.gem
```

- [Draft a new release](https://github.com/dduugg/yard-sorbet/releases) with changelog info, and include `pkg/yard-sorbet-0.5.2.gem` as an asset.