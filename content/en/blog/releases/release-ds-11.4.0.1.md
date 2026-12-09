---
title: "Digital Services Release 11.4.0.1"
description: Annotated release notes. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.0...11.4.0.1)
date: 2026-12-09
---

Patch release of the 11.4 line. One change: [PR #406](https://github.com/YCloudYUSA/yusaopeny/pull/406).
For the 11.4 upgrade itself see [Digital Services Release 11.4.0.0]({{< relref "/blog/releases/release-ds-11.4.0.0" >}})
and the [developer notes]({{< relref "/docs/developer/release-11.4.0.0" >}}).

## Updates & New Features

- **`composer update` works again on 11.4:**
  Composer now refuses packages with open security advisories. `drupal/media_directories` 2.2.x is covered by
  [SA-CONTRIB-2026-348](https://www.drupal.org/sa-contrib-2026-348) and
  [SA-CONTRIB-2026-349](https://www.drupal.org/sa-contrib-2026-349) (every version below 3.0.1; 2.2.x has no fix),
  so an 11.4.0.0 build without a lock file stopped with
  "these were not loaded, because they are affected by security advisories".
  The distribution no longer requires `drupal/media_directories`. It already uninstalls the module in
  `openy_post_update_a_migrate_media_directories_to_tags()` and `openy_post_update_deprecate_entity_browser_media_directories()`.
- **`drupal/entity_browser` is now required directly** (`^2.18`). Until now it came only through `media_directories`,
  and some sites still have it enabled, so its code stays.
- **Better Exposed Filters 7.1.2 or newer:**
  `drupal/better_exposed_filters` is raised to `^7.1.2`. 7.1.2 is the first release with the post updates
  `better_exposed_filters_post_update_remove_sort_options_unsupported_key` and
  `better_exposed_filters_post_update_scrollable_params`. Better Exposed Filters 8.0.0 (the Drupal 12 line) removes them,
  so a site has to run them on 11.4 before it can move to Drupal 12.

---

## Upgrade

```bash
composer update ycloudyusa/yusaopeny -W
drush updb -y
drush cr
```

If your own root `composer.json` still lists `drupal/media_directories`, remove it there too.

---

## Security

The same `composer update` brings `drupal/ckeditor5_premium_features` 1.8.8, which fixes
[SA-CONTRIB-2026-352](https://www.drupal.org/sa-contrib-2026-352). It is a dependency of the distribution, not a
direct requirement. Run `composer audit` on your own site after the update.

---

## What's Changed

### YCloudYUSA/yusaopeny
* Drop drupal/media_directories, require better_exposed_filters ^7.1.2 (SA-CONTRIB-2026-348, -349) in https://github.com/YCloudYUSA/yusaopeny/pull/406

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.0...11.4.0.1
