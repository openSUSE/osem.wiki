We are using [rubocop](https://github.com/bbatsov/rubocop) as a code style checker in our test suite. You can run it outside the continuous integration cycle with

```shell
bundle exec rubocop
```

You can learn more about the currently enabled rules in the [`.rubocop.yml`](https://github.com/openSUSE/osem/blob/master/.rubocop.yml) file.

Documentation about the defined [rules](http://rubydoc.info/github/bbatsov/rubocop/master/frames) can be found in modules [Cop::Lint](http://rubydoc.info/github/bbatsov/rubocop/master/Rubocop/Cop/Lint) and [Cop::Style](http://rubydoc.info/github/bbatsov/rubocop/master/Rubocop/Cop/Style) and [Cop:Rails](https://rubocop.readthedocs.io/en/latest/cops_rails/).
Additionally you can read through the [ruby style-guide](https://github.com/bbatsov/ruby-style-guide) to better understand core principles.

## Rubocop Git Hooks
We use [overcommit](https://github.com/brigade/overcommit) to automate Rubocop in pre-commit git hooks. You can activate it locally with:

1. Install overcommit gem
  ```shell
  gem install overcommit
  ```
2. Activate overcommit
  ```shell
  overcommit install
  ```

You can read through the current enabled hooks in the [`.overcommit.yml`](https://github.com/openSUSE/osem/blob/master/.overcommit.yml) file.
