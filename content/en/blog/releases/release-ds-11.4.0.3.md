---
title: "Digital Services Release 11.4.0.3"
description: Annotated release notes. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.4.0.3)
date: 2026-12-16
---

This is a patch release for the 11.4 line with a single change: [PR #424](https://github.com/YCloudYUSA/yusaopeny/pull/424), a backport of [PR #404](https://github.com/YCloudYUSA/yusaopeny/pull/404) by Kerry Knopp. For the 11.4 upgrade itself, see [Digital Services Release 11.4.0.0]({{< relref "/blog/releases/release-ds-11.4.0.0" >}}) and the [developer notes]({{< relref "/docs/developer/release-11.4.0.0" >}}).

## Bug Fixes

- **The GroupEx field purge no longer empties other deleted fields:**
  Previously, `openy_post_update_purge_groupex_field_data()` (shipped since 11.3.1.2) truncated every `field_deleted_%` table whenever `field_prgf_schedules_ref` was among the deleted fields. As a result, any other deleted field that cron had not purged yet lost its rows without going through the normal purge process, preventing file and image fields from releasing their `file_usage`.
  The post update now truncates only the deleted data and revision tables for `field_prgf_schedules_ref` and purges only that field, leaving all other deleted fields for cron.

---

## Upgrade

```bash
composer update ycloudyusa/yusaopeny -W
drush updb -y
drush cr
```

Because the post update keeps its name, sites that already ran `updb` on 11.3.1.2 or later will not run it again. This fix applies to sites updating from a release older than 11.3.1.2.

---

## What's Changed

### YCloudYUSA/yusaopeny
* 11.4.x: limit purge_groupex_field_data to field_prgf_schedules_ref's tables in https://github.com/YCloudYUSA/yusaopeny/pull/424

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.2...11.4.0.3
