We create releases for Phan whenever we want to get new bug fixes or features out to folks that choose to use stable releases.

As of this writing, we're supporting one active version: 6.x.y on the `v6` branch for the analysis of PHP 8.1 – 8.6 syntax.

The most recent release is [6.1.1](https://github.com/phan/phan/releases/tag/6.1.1) (Dec 19 2026).

- The `v5` branch is maintained for bug fixes only
- Support for versions predating 5.0.0 has been dropped

# Release Checklist

Releases are tagged from the **`v6`** branch. Make sure you are on `v6` and up to date before starting.

When creating a new release, make sure you do the following.

- [ ] Update version number and date of [NEWS.md](https://github.com/phan/phan/blob/v6/NEWS.md) ([example](https://github.com/phan/phan/commit/100677e9a898b55ccf73cf40f2273479ed1dc8e0)).
- [ ] Update version number under `CLI::PHAN_VERSION` in [\Phan\CLI](https://github.com/phan/phan/blob/v6/src/Phan/CLI.php#L87) ([example](https://github.com/phan/phan/commit/100677e9a898b55ccf73cf40f2273479ed1dc8e0#diff-c006dc0d81b8e98eb6a8596c2b5a099490ebd9370a9a5607b609ecde3e96a610)).
- [ ] Build Phar by running `internal/make_phar` and getting the output under `build/phan.phar`. See https://github.com/phan/phan/issues/880
  - `internal/make_phar` runs `composer install --no-dev` in your checkout, which removes the dev dependencies (PHPUnit). Run `composer install` afterwards to restore them.
- [ ] Generate a phar signature with `gpg -u identity@domain --detach-sign --output build/phan.phar.asc build/phan.phar` (See [#1759](https://github.com/phan/phan/issues/1759)). If this is a new key, mention the id and signature there ([example](https://github.com/phan/phan/issues/1759#issuecomment-2251391648)).
- [ ] [Create a new release](https://github.com/phan/phan/releases)
  - [ ] Set the Tag to be the new version number you are releasing.
  - [ ] Upload the `phan.phar` and `phan.phar.asc` files.
  - [ ] Make sure you **do not** mark it as "pre-release", unless we decide to release a release candidate or beta or alpha.
  - [ ] Copy or link the release notes from [NEWS.md](https://github.com/phan/phan/blob/v6/NEWS.md) into the release description.

After creating the new release, check [packagist.org/packages/phan/phan](https://packagist.org/packages/phan/phan) to make sure it picked up the new release.

# Post-Release Tasks

- [ ] Update `CLI::PHAN_VERSION` in `src/Phan/CLI.php` to `6.x.(y+1)-dev` ([example](https://github.com/phan/phan/commit/790e4f76301bc084c1024d3febd211c5ce01460c)), e.g. `6.1.2-dev` after 6.1.1. If the next release turns out to need a new minor version (e.g. because of a backwards incompatible change), rename the header and the version to `6.(x+1).0-dev` then.
- [ ] Add a new `6.x.(y+1)-dev` header to `NEWS.md`.
- [ ] Update the "most recent release" line at the top of this page.
- [ ] Update the most recent Phan version in the wiki, if any pages reference a specific version number (optional for patch releases).

# Updating the Wiki

When a release includes new features, update the relevant wiki pages so the documentation stays in sync. Common updates:

- **New config options** — Run the config doc auto-generator, then merge its changes into the wiki page:
  ```bash
  ./vendor/bin/phpunit tests/Phan/Internal/WikiConfigTest.php
  # If the test fails, the internal copy is out of date:
  cp internal/Phan-Config-Settings.md.new internal/Phan-Config-Settings.md
  # Compare the wiki page with it:
  diff /path/to/phan.wiki/Phan-Config-Settings.md internal/Phan-Config-Settings.md
  ```
  **Merge, don't copy.** The wiki page has text that the generated file does not have, and copying the generated file over the page deletes it: the "PHP version guards" section under `minimum_target_php_version`, a note under `enable_include_path_checks`, and a sentence about `directory_list` warnings under `exclude_file_regex`. Apply the changes from the generated file (the `>` lines of the diff) to the wiki page and keep those wiki-only parts. Text added to the comments in `src/Phan/Config.php` also goes into the configs that `phan --init` generates, so keep long explanations on the wiki.
  New settings also need a category entry in `tests/Phan/Internal/ConfigEntry.php` — without one they land in "misc" or are hidden. See [[Phan Config Settings|Phan-Config-Settings]].

- **New CLI flags** — Update [[Using Phan From Command Line|Using-Phan-From-Command-Line]].

- **New built-in plugins** — Update [[Built-in Plugins|Built-in-Plugins]].

- **New plugin capabilities** — Update [[Writing Plugins for Phan|Writing-Plugins-for-Phan]].

- **New issue types or analysis features** — Update [[Issue Types Reference|Issue-Types-Reference]] or the relevant annotation/type system page.

- **New PHP version support** — Update the page for that version, such as [[PHP 8.6 Support|PHP-8.6-Support]] or [[PHP 8.4/8.5 Support|PHP-8.4-8.5-Support]], or create a new page for the version and link it from [[Home]] and `_Sidebar.md`.

## Wiki Setup

Clone the wiki repo if you haven't already:
```bash
git clone https://github.com/phan/phan.wiki.git ~/phan.wiki
```

There is a mirror at `https://github.com/phan/wiki.git` that should be kept in sync. To push to both repos at once, add it as a second push URL:
```bash
cd ~/phan.wiki
git remote set-url --add --push origin https://github.com/phan/phan.wiki.git
git remote set-url --add --push origin https://github.com/phan/wiki.git
```

You only need to set this up once. After that, every `git push origin master` will update both repos.

## Pushing Wiki Changes

Push wiki changes directly to the `master` branch:
```bash
cd ~/phan.wiki
git add -A && git commit -m "Update docs for 6.x.y release"
git push origin master
```
