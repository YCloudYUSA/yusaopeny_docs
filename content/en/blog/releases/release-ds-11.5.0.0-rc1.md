---
title: "Digital Services Release 11.5.0.0-rc1"
description: First release candidate of the Drupal 11.5 line. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0-rc1)
date: 2026-12-15
---

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0-rc1

{{% alert title="Release candidate: test on staging first" color="warning" %}}
`11.5.0.0-rc1` is a pre-release for testing on staging. Keep live sites on
[11.4.0.2](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.4.0.2), which remains the latest release, until
`11.5.0.0` is out.
{{% /alert %}}

The 11.5 line is the 11.4 line plus only what Drupal core 11.5 needs. The admin UI stays on Toolbar, same as on 11.4.
For the 11.4 upgrade itself, see [Digital Services Release 11.4.0.0]({{< relref "/blog/releases/release-ds-11.4.0.0" >}}).

## Updates & New Features

- **Drupal core 11.5:**
  `drupal/core` and `drupal/core-composer-scaffold` are `^11.5` (built and tested on 11.5.0, PHP 8.5), and the profile
  requires core `^11.5`. Core 11.5 still ships every module that Drupal 12 removes, so no contrib copies are added.
- **Library order on core 11.5:**
  Core 11.5 loads library assets strictly by their declared dependencies. Two contrib modules relied on the old order and
  are now patched with the upstream fixes:
  - `drupal/webform`: [#3640961](https://www.drupal.org/node/3640961), fixes `jQuery is not defined` on pages with webform
    elements;
  - `drupal/ckeditor5_plugin_pack`: [#3645798](https://www.drupal.org/node/3645798), fixes CKEditor 5 fields failing to
    load.
- **Core patch [#3492438](https://www.drupal.org/node/3492438):**
  Uses only the source changes from merge request 14231, because its test hunk does not apply to core 11.5.0.
- **`composer/installers` `^2.4`:** same as in [11.4.0.2]({{< relref "/blog/releases/release-ds-11.4.0.2" >}}).

---

## Upgrade

From 11.4.0.2:

```bash
composer require ycloudyusa/yusaopeny:^11.5@RC -W
composer install
drush updb -y --no-cache-clear
drush cr
```

- **Run `composer install` a second time after the update.** `composer-patches` 1.x reads the patch list from packages
  installed before the update, so the distribution's new patches apply only on the second run.
- **`composer/installers` `^1` pins:** if your site root pins `composer/installers` to `^1`, directly or through its own
  packages, allow `^2.4` first, or the update will not resolve.
- **Your site's own libraries:** any library whose script uses `jQuery`, `Drupal`, or `once` must declare `core/jquery`,
  `core/drupal`, or `core/once` in its `*.libraries.yml`. On core 11.5, a missing dependency causes
  `jQuery is not defined`.

---

## Checked

- New site without a lock file: `drush si` with the `small_y` and `extended` presets.
- Update from an 11.4 database: `drush updb` runs `text_update_11001`; a second `drush updbst` reports no updates.
- Two site copies updated from core 11.4.14 to 11.5.0: `drush updb` passes, with no 5xx errors on pages crawled before
  and after.

---

## What's Changed

### YCloudYUSA/yusaopeny
* Start the 11.5 line: Drupal core 11.5 in https://github.com/YCloudYUSA/yusaopeny/pull/411
* 11.5.x: require composer/installers ^2.4 (advisory PKSA-34nn-8jjm-w4x3) in https://github.com/YCloudYUSA/yusaopeny/pull/416
* Patch webform and ckeditor5_plugin_pack for core 11.5 library order in https://github.com/YCloudYUSA/yusaopeny/pull/418
* chore: set distribution version 11.5.0.0-rc1 in https://github.com/YCloudYUSA/yusaopeny/pull/421

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0-rc1
