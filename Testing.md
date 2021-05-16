# Testing against brew

The humble unit tests in this repo can feel inadequate, so macOS users with brew installed can test changes on brew itself. To get started, clone the documentation browser:
```sh
git clone https://github.com/Homebrew/rubydoc.brew.sh.git
cd rubydoc.brew.sh
```
Edit the `Gemfile` to the sha at the head of your branch, e.g.:
```ruby
gem "yard-sorbet", git: 'https://github.com/dduugg/yard-sorbet.git', ref: '689f82ce47110abf4f52a34d7938f533480b4dc8'
```
Finally, [generate](https://github.com/Homebrew/rubydoc.brew.sh/blob/b7b6292/.github/workflows/tests.yml#L29-L30) the docs:
```sh
ln -s $(brew --repo) brew
bundle exec rake yard build
```