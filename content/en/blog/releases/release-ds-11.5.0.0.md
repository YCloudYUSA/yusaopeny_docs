---
title: "Digital Services Release 11.5.0.0"
description: First stable release of the Drupal 11.5 line. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0)
date: 2026-12-21
---

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0

YMCA Website Services 11.5.0.0 is the first stable release in the 11.5 line and updates sites to Drupal core 11.5.
For the earlier release candidates, see [Digital Services Release 11.5.0.0-rc1]({{< relref "/blog/releases/release-ds-11.5.0.0-rc1" >}})
and [11.5.0.0-rc2](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.5.0.0-rc2).

## What's new

Drupal 11.5 requires scripts to declare their core dependencies explicitly, or pages can fail with `jQuery is not defined`
errors. This release adds those missing dependencies across:

- The distribution's own modules
- Patches for Webform, CKEditor 5 Plugin Pack, Bootstrap Styles, and Layout Builder Blocks
- New releases of `openy_custom`, `openy_features`, `yusaopeny_gated_content`, and `yusaopeny_memberships`

## Fixed

- **JavaScript dependencies on Drupal 11.5:** Pages with webforms, CKEditor 5 fields, Layout Builder blocks and styles,
  alerts, events, class listings, Virtual Y, and memberships no longer throw JavaScript errors such as
  `jQuery is not defined`.
- **Database updates with removed form widgets:** Database updates no longer fail on form fields that reference removed
  widgets; the missing widget is replaced before core updates run.
- **Camp pages (`openy_lily` 1.2.4):** Camp pages that display an address no longer error, and large camp logos no
  longer overlap the menu.
- **Tables (`lb_table` 1.2.1):** Tables placed outside Table blocks no longer break page scripts.
- **Activity Finder (`yusaopeny_activity_finder` 7.4.2):** Activity Finder 4 opens on the results step without errors, and keyboard
  navigation for filters works again.
- **Security:** Updates Drupal core to 11.5.1 ([SA-CORE-2026-020](https://www.drupal.org/sa-core-2026-020)) and Guzzle
  to 7.19.1.

---

## Upgrade

Before you start, check two things:

- **`composer/installers`:** If your site pins `composer/installers` to `^1`, update that constraint to allow `^2.4` so
  Composer can resolve the update.
- **Custom modules and themes:** If a custom script uses `jQuery`, `Drupal`, or `once`, declare `core/jquery`,
  `core/drupal`, or `core/once` in its `*.libraries.yml` entry so it does not break on Drupal 11.5.

Run the update commands:

```bash
composer require ycloudyusa/yusaopeny:^11.5 -W
composer update -W
composer install
drush updb -y --no-cache-clear
drush cr
```

Why the extra Composer steps are needed:

- `composer update -W` also updates standalone packages required by your site, such as gated content, memberships, and
  `openy_lily`.
- `composer install` applies the distribution's patches, because Composer still uses the old patch list during the
  initial update run.

---

## Details

For the full list of patches and package versions, see the release candidate notes for
[11.5.0.0-rc1](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.5.0.0-rc1) and
[11.5.0.0-rc2](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.5.0.0-rc2).

Changes since `11.5.0.0-rc2` come from these package releases:

- `yusaopeny_gated_content` 2.0.3
- `yusaopeny_memberships` 4.1.1
- `yusaopeny_activity_finder` 7.4.2
- `openy_lily` 1.2.4
- `lb_table` 1.2.1

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.5.0.0
