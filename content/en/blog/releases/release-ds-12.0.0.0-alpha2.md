---
title: "Digital Services Release 12.0.0.0-alpha2"
description: Second Drupal 12 alpha, for testing only. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/12.0.0.0-alpha1...12.0.0.0-alpha2)
date: 2026-12-21
---

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/12.0.0.0-alpha1...12.0.0.0-alpha2

{{% alert title="Alpha: do not update live sites" color="warning" %}}
`12.0.0.0-alpha2` is the second distribution release for **Drupal 12 only** (`^12` constraint; it cannot be installed on Drupal 11). It is for testing only: **do not update live sites to it** — keep them on the latest release, [11.5.0.0](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.5.0.0).
{{% /alert %}}

GitHub release: [12.0.0.0-alpha2](https://github.com/YCloudYUSA/yusaopeny/releases/tag/12.0.0.0-alpha2). For changes introduced in the first alpha (removed modules, the core Navigation admin UI, and packages from drupal.org merge requests), see [Digital Services Release 12.0.0.0-alpha1]({{< relref "/blog/releases/release-ds-12.0.0.0-alpha1" >}}).

## Changes since 12.0.0.0-alpha1

- **Patches moved into the distribution:** patches previously kept in the root `composer.json` of [yusaopeny-project](https://github.com/YCloudYUSA/yusaopeny-project) are now declared in the distribution itself ([#419](https://github.com/YCloudYUSA/yusaopeny/pull/419)). Four now point to upstream merge requests instead of local files ([#420](https://github.com/YCloudYUSA/yusaopeny/pull/420)), the two datalayer patches are combined into one file ([#429](https://github.com/YCloudYUSA/yusaopeny/pull/429)), and the `ckeditor5_premium_features` patch was removed because 2.0.0 includes it ([#430](https://github.com/YCloudYUSA/yusaopeny/pull/430)).
- **`composer/installers` `^2.4`:** required because Packagist advisory PKSA-34nn-8jjm-w4x3 blocks all 1.x releases ([#412](https://github.com/YCloudYUSA/yusaopeny/pull/412)).
- **Field Group 5:** `drupal/field_group` 5 is now allowed so Drupal 12 sites can use 5.0.0-beta1 ([#410](https://github.com/YCloudYUSA/yusaopeny/pull/410)).
- **Database updates with removed form widgets:** `openy_update_11004` now replaces missing widget plugins before other updates run, preventing failures on those fields. Drupal 12 updates are renumbered to 12xxx ([#423](https://github.com/YCloudYUSA/yusaopeny/pull/423)).
- **GroupEx cleanup:** `purge_groupex_field_data` now touches only `field_prgf_schedules_ref` tables ([#426](https://github.com/YCloudYUSA/yusaopeny/pull/426)).

## Upgrade

These steps have not been run on a live site. Test on a copy first.

1. **Start from [11.5.0.0](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.5.0.0) and run `drush updb`.** Starting with this alpha, 11.5.0.0 is required before moving to Drupal 12.
2. **Copy the root entries from [yusaopeny-project `main`](https://github.com/YCloudYUSA/yusaopeny-project/blob/main/composer.json).** Third-party packages without a Drupal 12 release come from drupal.org merge request branches, and Composer reads those `repositories` and `require` entries only from the site root. Add them to your root before `https://packages.drupal.org/8`, along with `"minimum-stability": "dev"` and `"prefer-stable": true`. Patches now live in the distribution instead of the root, so keep `"enable-patching": true` in your root `extra`.
3. **Match the root constraints:** `ycloudyusa/yusaopeny` `12.0.0.0-alpha2` (or `^12 || dev-main`), `drupal/core` `^12`, and `drush/drush` `14.x-dev`.
4. **Check your site-specific requirements.** Any module your site requires directly without a Drupal 12-compatible release will block `composer update`. Remove any that are not enabled, and switch the rest to a version or merge request branch that allows Drupal 12.
5. **Run `composer update -W`, then run `composer install` again** so the distribution's patches are applied.
6. **Run `drush updb -y`, then `drush cr`.**
