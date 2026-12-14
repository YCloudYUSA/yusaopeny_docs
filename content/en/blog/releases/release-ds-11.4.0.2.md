---
title: "Digital Services Release 11.4.0.2"
description: Annotated release notes. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.1...11.4.0.2)
date: 2026-12-14
---

Patch release of the 11.4 line. Two changes: [PR #413](https://github.com/YCloudYUSA/yusaopeny/pull/413) and
[PR #415](https://github.com/YCloudYUSA/yusaopeny/pull/415).
For the 11.4 upgrade itself see [Digital Services Release 11.4.0.0]({{< relref "/blog/releases/release-ds-11.4.0.0" >}})
and the [developer notes]({{< relref "/docs/developer/release-11.4.0.0" >}}).

## Updates & New Features

- **`composer update` works again on 11.4:**
  Packagist advisory [PKSA-34nn-8jjm-w4x3](https://packagist.org/security-advisories/PKSA-34nn-8jjm-w4x3)
  (path traversal via a package-controlled install name) covers every `composer/installers` release before 2.4.0.
  Composer refuses packages with open advisories, and 11.4.0.1 required `composer/installers` `^1.2`, so a build without a
  lock file and any `composer update` stopped with
  "these were not loaded, because they are affected by security advisories ("PKSA-34nn-8jjm-w4x3")".
  The distribution now requires `composer/installers` `^2.4`.
- **The 11.4 line stays on Drupal core 11.4:**
  Drupal 11.5.0 is out. With `^11.4`, `composer update ycloudyusa/yusaopeny -W` moved an 11.4 site to core 11.5.0.
  `drupal/core` and `drupal/core-composer-scaffold` are now `^11.4, <11.5`. Drupal 11.5 comes with its own release line.

---

## Upgrade

```bash
composer update ycloudyusa/yusaopeny -W
drush updb -y
drush cr
```

The update brings `composer/installers` 2.4.0 and keeps Drupal core on 11.4.
A site that installs from its `composer.lock` without an update is not affected by the advisory.

---

## What's Changed

### YCloudYUSA/yusaopeny
* 11.4.x: require composer/installers ^2.4 (advisory PKSA-34nn-8jjm-w4x3) in https://github.com/YCloudYUSA/yusaopeny/pull/413
* 11.4.x: keep Drupal core on 11.4 (^11.4, <11.5) in https://github.com/YCloudYUSA/yusaopeny/pull/415

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.1...11.4.0.2
