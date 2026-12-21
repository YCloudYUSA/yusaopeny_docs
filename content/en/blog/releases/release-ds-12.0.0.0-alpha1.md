---
title: "Digital Services Release 12.0.0.0-alpha1"
description: First Drupal 12 alpha, for testing only. Full changelog on [GitHub](https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.1...12.0.0.0-alpha1)
date: 2026-12-09
---

**Full Changelog**: https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.1...12.0.0.0-alpha1

{{% alert title="Alpha: do not update live sites" color="warning" %}}
`12.0.0.0-alpha1` is the first release of the distribution for **Drupal 12 only** (constraints `^12`; it cannot be installed on Drupal 11). It is for testing: **live sites must not be updated to it** and stay on [11.4.0.1](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.4.0.1). An alpha for Drupal 11.5 may follow as a separate release.
{{% /alert %}}

{{% alert title="Upgrade path changed in 12.0.0.0-alpha2" color="info" %}}
Starting with [12.0.0.0-alpha2]({{< relref "/blog/releases/release-ds-12.0.0.0-alpha2" >}}), 11.5.0.0 is a required step: update your site to 11.5.0.0 and run `drush updb` before moving to Drupal 12. The Upgrade steps below remain as written for alpha1.
{{% /alert %}}

Package tables compare the 11.4 build (core 11.4.14, `ycloudyusa/yusaopeny` 11.4.0.0) with the Drupal 12 build lock of 2026-12-07, updated where a later change is named. Anything not confirmed is marked **unknown** or **to confirm**.

## Summary

YMCA Website Services 12.0 moves the distribution to **Drupal 12**:

- **Drupal Core 11.4.14 → 12.0.0-rc1** — a release candidate, not a stable core. 12.0.0 stable was [scheduled for the week of December 7, 2026](https://www.drupal.org/about/core/blog/12.0-beta-targets); when this draft was written (2026-12-08, morning UTC) the page https://www.drupal.org/project/drupal/releases/12.0.0 did not exist yet and the newest 12 release page was [12.0.0-rc1](https://www.drupal.org/project/drupal/releases/12.0.0-rc1) (27 November 2026). Core 12.0.0-rc1 requires PHP 8.5 or newer (core 11.4.14: 8.3).
- **Alpha, because of foreign packages** — 23 packages of other maintainers have no Drupal 12 release yet. The build takes them from the issue forks of their open drupal.org merge requests, and 12 more from development branches. A site root `composer.json` must carry the entries listed in [Upgrade](#upgrade). This stays true until those maintainers release, and the notes of every alpha and of the first full release will say so.
- **Admin UI on core Navigation** — core 12 has no Toolbar; `admin_toolbar` is gone.
- **Removed and replaced** — blazy, slick and slick_views; video_embed_field (core Media oEmbed); media_directories and entity_browser; admin_toolbar and toolbar; jquery_ui_tabs, jquery_ui_tooltip and other jQuery UI modules; google_analytics; the samoritano LinkedIn client. Existing sites are handled by update hooks and self-uninstalling stubs, listed in [Removed and replaced](#removed-and-replaced).
- **34 of our packages, and packages with our merge requests, changed** (listed one by one in [Package changes](#package-changes)). Of the 270 packages in both locks, 107 have another version, 9 are new and 34 are gone.

## Platform

| | 11.4 build | 12 build |
|---|---|---|
| Drupal Core | 11.4.14 | 12.0.0-rc1 |
| PHP required by core | 8.3 or newer | 8.5 or newer |
| Drush | 13.8.1 | 14.x-dev (development branch) |
| Symfony (20 packages changed) | 7.4.x (7.4.24 and 7.4.25 for most) | 8.2.0-RC1 for most, 8.1.x for two |
| Guzzle | 7.17.0 | 8.6.0 |
| Distribution `ycloudyusa/yusaopeny` | 11.4.0.1 | 12.0.0.0-alpha1 |
| Project template `yusaopeny-project` | 4.2.0 (latest tag) | `5.0.0-alpha1` (working, **to confirm**) |
| Admin UI | Toolbar and admin_toolbar | core Navigation |
| Activity Finder | 7.2.1 | 7.4.1 |
| Layout Builder (`y_lb`) | 5.2.2 | 5.4.1 |
| Carnation theme | 4.2.1 | 5.0.0 |
| Group Schedules (`openy_repeat`) | 4.1.0 | 4.4.0 |
| Upgrade tool | 4.3.0 | 5.0.0 |

Sources: the two lock files; core requirements are read from the `drupal/core` entries of both locks.

---

## Highlights

### Drupal 12 base

- Core 12.0.0-rc1, PHP 8.5, Symfony 8.2.0-RC1, Guzzle 8.6.0 and Drush 14.x-dev. Several of these are not stable releases yet (see [Known issues](#known-issues)).
- Core 12.0.0-rc1 has no Claro theme and no Contact, Shortcut, Telephone, Toolbar or History module (all exist in 11.4.14), and the `text_with_summary` field type moved out of the Text module. The build requires the contrib projects: `drupal/claro` 3.0.0, `drupal/contact` 1.0.0, `drupal/shortcut` 2.0.0, `drupal/telephone` 1.0.1 and `drupal/text_with_summary` 1.0.0.
- `openy_update_11004()` (in https://github.com/YCloudYUSA/yusaopeny/pull/388) installs `text_with_summary` on a site that has fields of that type: core 12 refuses to run any update while such a field exists and the module is off.
- The `core.libraries.yml` of core 12.0.0-rc1 has no `core/js-cookie` (11.4.14 has it). The Home Branch cookie is written by our own code in [openy_custom 4.0.0 and later](https://github.com/open-y-subprojects/openy_custom/pull/106).

### Admin UI on core Navigation

The profile depends on core `navigation` instead of `toolbar`, and `admin_toolbar` leaves the distribution. On an existing site, `drush updb` runs:

- `openy_update_12001()` installs `navigation` and moves the roles that held `access toolbar` to `access navigation`;
- then the self-uninstalling stubs `toolbar`, `admin_toolbar` and `admin_toolbar_tools` of [useless_machines 3.1.0](https://github.com/YCloudYUSA/useless_machines/releases/tag/3.1.0) uninstall those modules in their post updates.

### Packages without jQuery and without slick

- **jQuery removed from our scripts.** [openy_custom 5.0.0](https://github.com/open-y-subprojects/openy_custom/pull/107) (Home Branch, popups, search, CKEditor, system), [openy_features 6.1.0](https://github.com/open-y-subprojects/openy_features/pull/132) (Event, FAQ, location filter, classes listing, gallery), [yusaopeny_activity_finder 7.4.1](https://github.com/YCloudYUSA/yusaopeny_activity_finder/pull/90) and [y_pef_schedule 2.4.1](https://github.com/YCloudYUSA/y_pef_schedule/pull/28) (jQuery and Select2 removed from the schedule application). Some scripts still use jQuery 4 where Bootstrap 4's modal and collapse need it.
- **Home Branch plugin API changed** in openy_custom 5.0.0 (the reason it is a major release). Custom code or theme overrides written against the old Home Branch jQuery plugin or its jQuery events must be changed the same way.
- **Carousels without slick.** `openy_carnation` 5.0.0 and `openy_node_alert` 3.0.2 use CSS scroll-snap instead of slick (see [Removed and replaced](#removed-and-replaced)).

### Upgrade tool 5.0.0

[upgrade_tool 5.0.0](https://git.drupalcode.org/project/upgrade_tool/-/merge_requests/16) replaces the upgrade log entities and dashboard with a config change tracker: a report page at `/admin/config/development/upgrade-tool` and the drush commands `upgrade-tool:status` and `upgrade-tool:diff`. Extensions opt in with `upgrade_tool_tracked: true` in their info file. The old log tables are renamed (`..._legacy`), no data is dropped. This is a major release: the log entity type, its forms, actions and services are gone.

### Other releases for Drupal 12

- [openy_map 7.0.1](https://github.com/open-y-subprojects/openy_map/releases/tag/7.0.1) and [openy_hours_formatter 3.3.0](https://github.com/open-y-subprojects/openy_hours_formatter/releases/tag/3.3.0) (openy_map: a core 12 fix for a `renderPlain()` 500 and scripts without jQuery; openy_hours_formatter: the today-hours script without jQuery).
- [ws_event 3.0.0](https://www.drupal.org/project/ws_event/releases/3.0.0) needs `openy_features ^6.0`; [lb_related_events_blocks 2.2.0](https://www.drupal.org/project/lb_related_events_blocks/releases/2.2.0) admits it.
- [y_lb 5.4.1](https://github.com/YCloudYUSA/y_lb/pull/323) accepts `drupal/simple_sitemap` `^4.1 || ^5.0 || 5.x-dev`: no `simple_sitemap` release admits core 12, so the build uses its `5.x` branch.
- Foreign packages that got a Drupal 12 release with changes from our merge requests: [better_exposed_filters 8.0.0](https://www.drupal.org/project/better_exposed_filters/releases/8.0.0), [draggableviews 3.0.0](https://www.drupal.org/project/draggableviews/releases/3.0.0), [vendor_stream_wrapper 3.0.0](https://www.drupal.org/project/vendor_stream_wrapper/releases/3.0.0).

---

## Removed and replaced

Every item below is gone from the 12 lock. "Existing sites" says what `drush updb` does on a site that still has it.

| Removed | Replaced by | Existing sites |
|---|---|---|
| `drupal/blazy`, `drupal/slick`, `drupal/slick_views`, `npm-asset/blazy`, `npm-asset/slick-carousel` | core image formatter with lazy loading; CSS scroll-snap carousels in `openy_carnation` 5.0.0 and `openy_node_alert` 3.0.2 | Stubs `blazy`, `blazy_layout`, `blazy_ui`, `slick`, `slick_ui`, `slick_views` in [useless_machines 3.1.0](https://github.com/YCloudYUSA/useless_machines/releases/tag/3.1.0) uninstall the modules; [lb_branch_amenities_blocks 4.0.0](https://www.drupal.org/project/lb_branch_amenities_blocks/releases/4.0.0) runs `lb_branch_amenities_blocks_update_10002()` (blazy formatter → core `media_thumbnail`). The 11.4 notes already moved other blazy formatters to the core image formatter ([#158](https://github.com/YCloudYUSA/yusaopeny_docs/issues/158)). |
| `drupal/video_embed_field` | core Media oEmbed source (video media type, `oembed_textfield` widget, `oembed` formatter) | `openy_media_video_update_10002()` and `openy_media_video_update_10003()` in [openy_features 6.1.0](https://github.com/open-y-subprojects/openy_features/releases/tag/6.1.0) convert media types, fields and displays; stubs `video_embed_field`, `video_embed_media`, `video_embed_wysiwyg` and `vem_migrate_oembed` in useless_machines 3.1.0. Behaviour change: the `autoplay` and `responsive` options are gone (fixed-size oEmbed iframe). |
| `drupal/media_directories`, `drupal/entity_browser` | core Media Library with Media Tags ([#138](https://github.com/YCloudYUSA/yusaopeny_docs/issues/138)) | `openy_post_update_a_migrate_media_directories_to_tags()` and `openy_post_update_deprecate_entity_browser_media_directories()` of the [profile](https://github.com/YCloudYUSA/yusaopeny/blob/main/openy.post_update.php) already uninstall them on 11.4; 12 drops the Composer requirements. [11.4.0.1](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.4.0.1) requires `drupal/entity_browser` `^2.18` directly because some sites still have it enabled (2 of 26 in one cluster audit); the 12 build has no `entity_browser`, so such a site must uninstall it before the move to 12. |
| `drupal/admin_toolbar`, core `toolbar` | core Navigation | `openy_update_12001()` (see above); stubs in useless_machines 3.1.0 uninstall the modules. |
| `drupal/jquery_ui_tabs`, `drupal/jquery_ui_tooltip`, `drupal/jquery_ui_autocomplete`, `drupal/jquery_ui_menu`, `drupal/jquery_ui_touch_punch` | nothing: no code of the 12 build attaches their libraries or calls `.tabs()` or `.tooltip()`. A theme that needs the jQuery UI tabs or tooltip attaches its own library. | Stubs of the same names in useless_machines 3.1.0 ([PR 19](https://github.com/YCloudYUSA/useless_machines/pull/19) for tabs and tooltip) uninstall the modules. In one cluster audit of 26 sites, tabs and tooltip were each enabled on 24 to 26 of them. `drupal/jquery_ui` itself stays (development branch). |
| `drupal/google_analytics` | `drupal/google_tag` | `openy_post_update_uninstall_google_analytics()` of the [profile](https://github.com/YCloudYUSA/yusaopeny/blob/main/openy.post_update.php) uninstalls it on 11.4; configure Google Tag at `/admin/config/services/google_tag` first. |
| `openy_tour`, `openy_prgf_group_schedules`, `openy_group_schedules`, `openy_gxp` | removed with the old Tour and GroupEx Pro code | Self-uninstalling stubs in useless_machines 3.1.0 ([PR 18](https://github.com/YCloudYUSA/useless_machines/pull/18)). |
| `samoritano/linkedin-api-php-client-v2` | fork [ycloudyusa/linkedin-api-php-client 0.2.1](https://github.com/YCloudYUSA/linkedin-api-php-client/releases/tag/0.2.1) with a Guzzle 8 fix; it declares `replace` for the old name ([PR 1](https://github.com/YCloudYUSA/linkedin-api-php-client/pull/1)) | Nothing to do; `drupal/social_feed_fetcher` 3.2.1 stays. Whether the LinkedIn feed works on a site was not run. |
| `consolidation/robo` (dev), `oomphinc/composer-installers-extender`, asset-packagist `npm-asset/*` (dropzone, jquery-ui-touch-punch, jquery.easing) | the Dropzone library comes as `library-dropzone/dropzone` 5.9.3 (package repository in the root, see below) | Composer only. |

---

## Package changes

All tables compare the two lock files. The dev packages of both locks (3 and 82; test and lint tooling) are not compared.

### Core and tooling

| Package | 11.4 | 12 |
|---|---|---|
| `drupal/core` | 11.4.14 | 12.0.0-rc1 |
| `drupal/core-composer-scaffold` | 11.4.14 | 12.0.0-rc1 |
| `drush/drush` | 13.8.1 | 14.x-dev |

### Our packages (34 changed or new)

Links go to the public release of each package.

| Package | 11.4 | 12 | Release |
|---|---|---|---|
| `drupal/better_exposed_filters` | 7.2.0 | 8.0.0 | [8.0.0](https://www.drupal.org/project/better_exposed_filters/releases/8.0.0) |
| `drupal/draggableviews` | 2.1.5 | 3.0.0 | [3.0.0](https://www.drupal.org/project/draggableviews/releases/3.0.0) |
| `drupal/lb_accordion` | 3.2.0 | 4.0.1 | [4.0.1](https://www.drupal.org/project/lb_accordion/releases/4.0.1) |
| `drupal/lb_branch_amenities_blocks` | 3.1.0 | 4.0.0 | [4.0.0](https://www.drupal.org/project/lb_branch_amenities_blocks/releases/4.0.0) |
| `drupal/lb_branch_hours_blocks` | 3.1.0 | 3.4.0 | [3.4.0](https://www.drupal.org/project/lb_branch_hours_blocks/releases/3.4.0) |
| `drupal/lb_grid_cta` | 4.1.1 | 4.1.2 | [4.1.2](https://www.drupal.org/project/lb_grid_cta/releases/4.1.2) |
| `drupal/lb_hero` | 2.1.0 | 2.1.1 | [2.1.1](https://www.drupal.org/project/lb_hero/releases/2.1.1) |
| `drupal/lb_promo` | 2.1.0 | 2.2.1 | [2.2.1](https://www.drupal.org/project/lb_promo/releases/2.2.1) |
| `drupal/lb_related_events_blocks` | 2.1.0 | 2.2.0 | [2.2.0](https://www.drupal.org/project/lb_related_events_blocks/releases/2.2.0) |
| `drupal/openy_carnation` | 4.2.1 | 5.0.0 | [5.0.0](https://www.drupal.org/project/openy_carnation/releases/5.0.0) |
| `drupal/openy_mappings` | 1.2.0 | 1.3.0 | [1.3.0](https://www.drupal.org/project/openy_mappings/releases/1.3.0) |
| `drupal/openy_repeat` | 4.1.0 | 4.4.0 | [4.4.0](https://www.drupal.org/project/openy_repeat/releases/4.4.0) |
| `drupal/upgrade_tool` | 4.3.0 | 5.0.0 | [5.0.0](https://www.drupal.org/project/upgrade_tool/releases/5.0.0) |
| `drupal/vendor_stream_wrapper` | 2.1.0 | 3.0.0 | [3.0.0](https://www.drupal.org/project/vendor_stream_wrapper/releases/3.0.0) |
| `drupal/ws_colorway_canada` | 2.1.0 | 2.1.1 | [2.1.1](https://www.drupal.org/project/ws_colorway_canada/releases/2.1.1) |
| `drupal/ws_event` | 2.1.0 | 3.0.0 | [3.0.0](https://www.drupal.org/project/ws_event/releases/3.0.0) |
| `drupal/ws_promotion` | 2.1.0 | 2.2.0 | [2.2.0](https://www.drupal.org/project/ws_promotion/releases/2.2.0) |
| `drupal/ws_small_y` | 2.2.0 | 2.3.0 | [2.3.0](https://www.drupal.org/project/ws_small_y/releases/2.3.0) |
| `drupal/y_camp` | 3.1.0 | 3.1.1 | [3.1.1](https://www.drupal.org/project/y_camp/releases/3.1.1) |
| `drupal/y_lb_article` | 2.1.0 | 2.2.1 | [2.2.1](https://www.drupal.org/project/y_lb_article/releases/2.2.1) |
| `open-y-subprojects/openy_custom` | 3.3.1 | 5.0.0 | [5.0.0](https://github.com/open-y-subprojects/openy_custom/releases/tag/5.0.0) |
| `open-y-subprojects/openy_demo_content` | 2.7.0 | 2.8.0 | [2.8.0](https://github.com/open-y-subprojects/openy_demo_content/releases/tag/2.8.0) |
| `open-y-subprojects/openy_features` | 5.4.0 | 6.1.0 | [6.1.0](https://github.com/open-y-subprojects/openy_features/releases/tag/6.1.0) |
| `open-y-subprojects/openy_focal_point` | 2.2.0 | 2.3.0 | [2.3.0](https://github.com/open-y-subprojects/openy_focal_point/releases/tag/2.3.0) |
| `open-y-subprojects/openy_hours_formatter` | 3.1.0 | 3.3.0 | [3.3.0](https://github.com/open-y-subprojects/openy_hours_formatter/releases/tag/3.3.0) |
| `open-y-subprojects/openy_map` | 6.1.0 | 7.0.1 | [7.0.1](https://github.com/open-y-subprojects/openy_map/releases/tag/7.0.1) |
| `open-y-subprojects/openy_node_alert` | 2.5.0 | 3.0.2 | [3.0.2](https://github.com/open-y-subprojects/openy_node_alert/releases/tag/3.0.2) |
| `ycloudyusa/linkedin-api-php-client` | - | 0.2.1 | [0.2.1](https://github.com/YCloudYUSA/linkedin-api-php-client/releases/tag/0.2.1) |
| `ycloudyusa/useless_machines` | 2.2.0 | 3.1.0 | [3.1.0](https://github.com/YCloudYUSA/useless_machines/releases/tag/3.1.0) |
| `ycloudyusa/y_lb` | 5.2.2 | 5.4.1 | [5.4.1](https://github.com/YCloudYUSA/y_lb/releases/tag/5.4.1) |
| `ycloudyusa/y_lb_demo_content` | 5.2.0 | 5.3.0 | [5.3.0](https://github.com/YCloudYUSA/y_lb_demo_content/releases/tag/5.3.0) |
| `ycloudyusa/y_pef_schedule` | 2.2.0 | 2.4.1 | [2.4.1](https://github.com/YCloudYUSA/y_pef_schedule/releases/tag/2.4.1) |
| `ycloudyusa/yusaopeny` | 11.4.0.1 | 12.0.0.0-alpha1 | [12.0.0.0-alpha1](https://github.com/YCloudYUSA/yusaopeny/releases/tag/12.0.0.0-alpha1) |
| `ycloudyusa/yusaopeny_activity_finder` | 7.2.1 | 7.4.1 | [7.4.1](https://github.com/YCloudYUSA/yusaopeny_activity_finder/releases/tag/7.4.1) |

35 more of our packages have the same version in both locks.

### Foreign packages from an issue fork or a package repository (23)

The "MR" column links the drupal.org merge request the fork belongs to (state read from the drupal.org GitLab API on 2026-12-08: all open except one, marked).

| Package | 11.4 | 12 | MR |
|---|---|---|---|
| `drupal/addtoany` | 2.0.7 | dev-3629641-drupal-12-compatibility | [!35](https://git.drupalcode.org/project/addtoany/-/merge_requests/35) |
| `drupal/bootstrap_layout_builder` | 2.2.2 | 2.3.0 | [!40](https://git.drupalcode.org/project/bootstrap_layout_builder/-/merge_requests/40) |
| `drupal/config_update` | 2.0.0-alpha4 | 2.1.0 | [!22](https://git.drupalcode.org/project/config_update/-/merge_requests/22) |
| `drupal/crop` | 2.6.0 | dev-3596855-d12-readiness | [!38](https://git.drupalcode.org/project/crop/-/merge_requests/38) |
| `drupal/csv_serialization` | 4.0.1 | dev-3629655-drupal-12-compatibility-4-x | [!49](https://git.drupalcode.org/project/csv_serialization/-/merge_requests/49) |
| `drupal/datalayer` | 2.1.2 | 2.2.0 | [!18](https://git.drupalcode.org/project/datalayer/-/merge_requests/18) |
| `drupal/daterange_compact` | 2.1.2 | 2.2.0 | [!13](https://git.drupalcode.org/project/daterange_compact/-/merge_requests/13) |
| `drupal/easy_breadcrumb` | 2.0.11 | dev-d12 | [!234](https://git.drupalcode.org/project/easy_breadcrumb/-/merge_requests/234) |
| `drupal/editor_advanced_link` | 2.3.4 | dev-3622548-drupal-12-compatibility-2-3-x | [!60](https://git.drupalcode.org/project/editor_advanced_link/-/merge_requests/60) |
| `drupal/entity_clone` | 2.2.0-beta1 | dev-project-update-bot-only | [!117](https://git.drupalcode.org/project/entity_clone/-/merge_requests/117) |
| `drupal/field_group` | 4.0.0 | dev-3598196-automated-drupal-12 | [!150](https://git.drupalcode.org/project/field_group/-/merge_requests/150) (closed, replaced by !160) |
| `drupal/focal_point` | 2.1.3 | dev-3634508-drupal-12-readiness | [!67](https://git.drupalcode.org/project/focal_point/-/merge_requests/67) |
| `drupal/image_widget_crop` | dev-2.x | dev-project-update-bot-only | [!56](https://git.drupalcode.org/project/image_widget_crop/-/merge_requests/56) |
| `drupal/layout_builder_blocks` | 1.1.3 | 1.2.0 | [!9](https://git.drupalcode.org/project/layout_builder_blocks/-/merge_requests/9) |
| `drupal/node_revision_delete` | 2.0.3 | dev-project-update-bot-only | [!76](https://git.drupalcode.org/project/node_revision_delete/-/merge_requests/76) |
| `drupal/plugin` | 2.14.0 | 2.15.0 | [!17](https://git.drupalcode.org/project/plugin/-/merge_requests/17) |
| `drupal/protected_pages` | 3.0.0 | dev-3617359-d12-update | [!58](https://git.drupalcode.org/project/protected_pages/-/merge_requests/58) |
| `drupal/scheduler` | 2.2.3 | dev-3596057-support-attribute-discovery | [!303](https://git.drupalcode.org/project/scheduler/-/merge_requests/303) |
| `drupal/schema_metatag` | 3.0.4 | dev-drupal12 | [!130](https://git.drupalcode.org/project/schema_metatag/-/merge_requests/130) |
| `drupal/svg_image` | 3.2.5 | dev-3603443-automated-drupal-12 | [!66](https://git.drupalcode.org/project/svg_image/-/merge_requests/66) |
| `drupal/views_data_export` | 1.10.0 | dev-3456943-php-attributes | [!107](https://git.drupalcode.org/project/views_data_export/-/merge_requests/107) |
| `drupal/views_infinite_scroll` | 2.0.4 | 2.1.0 | [!37](https://git.drupalcode.org/project/views_infinite_scroll/-/merge_requests/37) |
| `drupal/webform` | 6.3.1 | dev-3603992-drupal-12-keep-drupal-10 | [!972](https://git.drupalcode.org/project/webform/-/merge_requests/972) |

### Foreign packages on a development branch (12)

The build root requires the development branch of these projects instead of a tagged release. The reason per package is not listed in this draft (**to confirm**).

| Package | 11.4 | 12 |
|---|---|---|
| `drupal/address` | 2.0.6 | dev-2.1.x |
| `drupal/ckeditor5_paste_filter` | 1.1.1 | dev-1.1.x |
| `drupal/dropzonejs` | 2.11.0 | dev-2.x |
| `drupal/entity` | 1.8.0 | dev-1.x |
| `drupal/exif_orientation` | 1.6.0 | dev-1.x |
| `drupal/jquery_ui` | 1.8.0 | dev-1.x |
| `drupal/paragraphs` | 1.23.0 | dev-1.x |
| `drupal/rabbit_hole` | 1.3.0 | dev-1.x |
| `drupal/redirect` | 1.13.0 | dev-1.x |
| `drupal/search_api_solr` | 4.4.0 | dev-4.4.x |
| `drupal/simple_sitemap` | 4.2.3 | dev-5.x |
| `drupal/token_filter` | 2.2.1 | dev-2.x |

### Added and removed

<details>
<summary>9 added, 34 removed</summary>

Added: `drupal/claro` 3.0.0, `drupal/contact` 1.0.0, `drupal/datetime_flatpickr` 3.0.8, `drupal/shortcut` 2.0.0, `drupal/telephone` 1.0.1, `drupal/text_with_summary` 1.0.0, `library-dropzone/dropzone` 5.9.3, `symfony/polyfill-php82` v1.43.0, `ycloudyusa/linkedin-api-php-client` 0.2.1.

Removed: `consolidation/robo` 5.2.4, `consolidation/self-update` 3.2.1, `drupal/admin_toolbar` 3.6.3, `drupal/blazy` 3.0.19, `drupal/entity_browser` 2.18.0, `drupal/google_analytics` 4.0.3, `drupal/jquery_ui_autocomplete` 2.1.0, `drupal/jquery_ui_menu` 2.1.0, `drupal/jquery_ui_tabs` 2.1.0, `drupal/jquery_ui_tooltip` 2.1.0, `drupal/jquery_ui_touch_punch` 1.1.2, `drupal/media_directories` dev-2.2.x, `drupal/slick` 3.0.8, `drupal/slick_views` 3.0.3, `drupal/video_embed_field` 3.1.1, `kevinrob/guzzle-cache-middleware` 6.0.0, `library-jaypan/jquery_colorpicker` 1.0.1, `npm-asset/blazy` 1.8.2, `npm-asset/dropzone` 5.9.3, `npm-asset/jquery-ui-touch-punch` 0.2.3, `npm-asset/jquery.easing` 1.4.1, `npm-asset/slick-carousel` 1.8.1, `oomphinc/composer-installers-extender` 2.0.1, `phootwork/collection` v3.2.3, `phootwork/lang` v3.2.3, `phpowermove/docblock` v4.0, `politsin/jquery-ui-touch-punch` 1.0, `psr/cache` 3.0.0, `ralouphie/getallheaders` 3.0.3, `samoritano/linkedin-api-php-client-v2` 0.1.4, `symfony/cache` v8.1.13, `symfony/cache-contracts` v3.8.1, `symfony/polyfill-php81` v1.38.1, `symfony/polyfill-php83` v1.43.0.

</details>

### The rest

36 other packages have a new version, 20 of them Symfony (see [Platform](#platform)). Other notable ones: `guzzlehttp/guzzle` 7.17.0 → 8.6.0, `drupal/geolocation` 3.15.0 → 4.1.1, `drupal/twig_tweak` 3.4.2 → 4.0.0-rc2, `drupal/inline_entity_form` 3.0.0-rc21 → 3.1.0, `drupal/tzfield` 1.14.0 → 2.0.0, `drupal/date_augmenter` 1.1.3 → 2.0.0.

---

## Upgrade

Draft steps; nothing here was run on a live site. Try them on a copy first.

1. **Start from [11.4.0.1](https://github.com/YCloudYUSA/yusaopeny/releases/tag/11.4.0.1), on a copy of the site, with `drush updb` run.** [Core 12.0.0-rc1](https://www.drupal.org/project/drupal/releases/12.0.0-rc1) asks sites to update from the latest 11.3 or newer; 11.5 is not a required step. Do not update a live site to this alpha. Uninstall `entity_browser` if it is still enabled (see [Removed and replaced](#removed-and-replaced)).
   - **Better Exposed Filters 7.2.0 (at least 7.1.2) first, with `drush updb` on 11.4.** [better_exposed_filters 8.0.0](https://www.drupal.org/project/better_exposed_filters/releases/8.0.0) removes the post updates `better_exposed_filters_post_update_remove_sort_options_unsupported_key` and `better_exposed_filters_post_update_scrollable_params`, which came with 7.1.2. A site that has not run them stops `drush updb` on 12 with "The installed version of the Better Exposed Filters module is too old to update. Update to a version prior to 8.0.0 first". 11.4.0.1 requires `^7.1.2`; check `composer show drupal/better_exposed_filters` before the update.
2. **Copy the root entries.** Composer reads `repositories` and patches only from the root package, so a site's own `composer.json` must carry the entries below, as the root of [`yusaopeny-project` `main`](https://github.com/YCloudYUSA/yusaopeny-project/blob/main/composer.json) does. Add them to the existing `repositories` before `https://packages.drupal.org/8`.
3. **Keep `"minimum-stability": "dev"` and `"prefer-stable": true`** in the root. The entries pull development branches; `prefer-stable` keeps everything else on releases.
4. **Allow the plugin** `symfony/runtime` (`"config": { "allow-plugins": { "symfony/runtime": true } }`) if the root does not have it yet.
5. **Set the constraints** as in the `yusaopeny-project` root: `ycloudyusa/yusaopeny` `^12 || dev-main` (any 12 release; `main` until then), `drupal/core` `^12`, `drush/drush` `14.x-dev`, `drupal/search_api` `^1.44.0`.
6. **Run `composer update`.** The 11.4 notes used `composer update -W`; whether the alpha needs `-W` is not tested.
7. **Run `drush updb -y`, then `drush cr`.** This runs the hooks, post updates and stubs of [Removed and replaced](#removed-and-replaced).
8. Check custom code: Home Branch overrides (see Highlights), Toolbar or admin_toolbar permissions and CSS, templates that attach `slick/*` or `blazy/*` libraries, and any code that calls a jQuery UI tab or tooltip.

### Root entries for packages on drupal.org merge request branches

Exact `repositories` and `require` entries of the current build. The `vcs` entries find the package by its `composer.json`; the `package` entries are needed where the branch has no usable `composer.json` or caps core below 12, and pin the commit. Issue-fork URLs on git.drupalcode.org are public.

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/csv_serialization-3629655.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/easy_breadcrumb-3597449.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/editor_advanced_link-3622548.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/protected_pages-3617359.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/svg_image-3603443.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/addtoany-3629641.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/entity_clone-3597662.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/node_revision_delete-3601572.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/views_data_export-3456943.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/focal_point-3634508.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/image_widget_crop-3610234.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/schema_metatag-3602680.git"
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/bootstrap_layout_builder",
        "version": "2.3.0",
        "type": "drupal-module",
        "require": {
          "drupal/bootstrap_styles": "^1.2.0"
        },
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/bootstrap_layout_builder-3629648.git",
          "reference": "de9b20a1eab1b35abf9b5e41ea2cf94c535e5a00"
        }
      }
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/datalayer",
        "version": "2.2.0",
        "type": "drupal-module",
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/datalayer-3597036.git",
          "reference": "635c5a69da051c0ec6ce4fdd2544ee35348e0388"
        }
      }
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/layout_builder_blocks",
        "version": "1.2.0",
        "type": "drupal-module",
        "require": {
          "drupal/bootstrap_styles": "^1.1 || ^2.0"
        },
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/layout_builder_blocks-3599540.git",
          "reference": "95d540eac52850c661252df1782535837639393f"
        }
      }
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/field_group-3598196.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/scheduler-3596057.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/webform-3603992.git"
    },
    {
      "type": "vcs",
      "url": "https://git.drupalcode.org/issue/crop-3596855.git"
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/plugin",
        "version": "2.15.0",
        "type": "drupal-module",
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/plugin-3624808.git",
          "reference": "fe7054753fa5df7265fdb11756452fe9265c59fb"
        }
      }
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/config_update",
        "version": "2.1.0",
        "type": "drupal-module",
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/config_update-3629653.git",
          "reference": "e859635153499c1b903c96fb81ebfa2c39de3147"
        }
      }
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/views_infinite_scroll",
        "version": "2.1.0",
        "type": "drupal-module",
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/views_infinite_scroll-3604782.git",
          "reference": "51ae1e89c3572907be431e47030578214d12a840"
        }
      }
    },
    {
      "type": "package",
      "package": {
        "name": "drupal/daterange_compact",
        "version": "2.2.0",
        "type": "drupal-module",
        "source": {
          "type": "git",
          "url": "https://git.drupalcode.org/issue/daterange_compact-3629657.git",
          "reference": "6b69de6d922579c2468b85cca75388099ac93f6d"
        }
      }
    }
  ],
  "require": {
    "drupal/metatag": "~2.2.8",
    "drupal/csv_serialization": "dev-3629655-drupal-12-compatibility-4-x#cfc71af4685f456de148f4634edcc5ebd7d213c9 as 4.1.0",
    "drupal/easy_breadcrumb": "dev-d12#63d73e791d417badb82cfc231478e17437b7651c as 2.1.0",
    "drupal/editor_advanced_link": "dev-3622548-drupal-12-compatibility-2-3-x#69579a48a6ac2373949cd29845abbade332ba500 as 2.4.0",
    "drupal/protected_pages": "dev-3617359-d12-update#ef1564bb5f597250e81e5b1cf743036851b50768 as 3.1.0",
    "drupal/svg_image": "dev-3603443-automated-drupal-12#8da15c31e626d346d1586151cdc2d60e10ac312a as 3.3.0",
    "drupal/addtoany": "dev-3629641-drupal-12-compatibility#03fd2c1d6e07d60a9b60d9610193a982d21c0dd5 as 2.1.0",
    "drupal/entity_clone": "dev-project-update-bot-only#33db72d47be3f40fb83e41dcd2e6bf0dbff33c9e as 2.3.0",
    "drupal/node_revision_delete": "dev-project-update-bot-only#cdfb850164a052b2773f747d029bcfd47a5acffb as 2.2.0",
    "drupal/views_data_export": "dev-3456943-php-attributes#79edfe845b243c3bbc05a56bd65cb5bc828e11fd as 1.11.0",
    "drupal/bootstrap_layout_builder": "2.3.0",
    "drupal/datalayer": "2.2.0",
    "drupal/layout_builder_blocks": "1.2.0",
    "drupal/crop": "dev-3596855-d12-readiness#1e3900b27160cef058a98feeb52ece1e6878f793 as 2.7.0",
    "drupal/focal_point": "dev-3634508-drupal-12-readiness#5be29b6099103667990ea13f7a708be5b94243db as 2.2.0",
    "drupal/image_widget_crop": "dev-project-update-bot-only#23b3ecc58950da5397af9d32fc0aca08c0de278a as 3.1.0",
    "drupal/schema_metatag": "dev-drupal12#86f2e8f5c8ddeba479dda751cf9fe2f5f985e73e as 3.2.0",
    "drupal/field_group": "dev-3598196-automated-drupal-12#1eba94be99374537142566e37051c6e93c4bb74b as 4.2.0",
    "drupal/scheduler": "dev-3596057-support-attribute-discovery#2293b5b2a3bdff24e130adc5c5656f7309cda907 as 2.4.0",
    "drupal/webform": "dev-3603992-drupal-12-keep-drupal-10#c292d23528fcec2c203d5376e2bfa280692c65c8 as 6.4.0",
    "drupal/plugin": "2.15.0",
    "drupal/config_update": "2.1.0",
    "drupal/views_infinite_scroll": "2.1.0",
    "drupal/daterange_compact": "2.2.0"
  }
}
```

### Other root entries of the current build

These are not merge request branches: the distribution itself, the development branches named above, the core constraint, Drush, `search_api` (1.44.0 is the first release whose patches below apply), the datetime_flatpickr module and the Dropzone library. Source: the root of `yusaopeny-project` `main`.

```json
{
  "repositories": [
    {
      "type": "package",
      "package": {
        "name": "library-dropzone/dropzone",
        "version": "5.9.3",
        "type": "drupal-library",
        "dist": {
          "url": "https://registry.npmjs.org/dropzone/-/dropzone-5.9.3.tgz",
          "type": "tar",
          "shasum": "b3070ae090fa48cbc04c17535635537ca72d70d6"
        }
      }
    }
  ],
  "require": {
    "ycloudyusa/yusaopeny": "^12 || dev-main",
    "cweagans/composer-patches": "^1.0 || ^2.0",
    "drupal/core": "^12",
    "drush/drush": "14.x-dev",
    "drupal/search_api": "^1.44.0",
    "drupal/datetime_flatpickr": "^3.0",
    "library-dropzone/dropzone": "5.9.3",
    "drupal/rabbit_hole": "1.x-dev",
    "drupal/address": "2.1.x-dev",
    "drupal/ckeditor5_paste_filter": "1.1.x-dev",
    "drupal/dropzonejs": "2.x-dev",
    "drupal/entity": "1.x-dev",
    "drupal/exif_orientation": "1.x-dev",
    "drupal/jquery_ui": "1.x-dev",
    "drupal/paragraphs": "1.x-dev",
    "drupal/redirect": "1.x-dev",
    "drupal/search_api_solr": "4.4.x-dev",
    "drupal/token_filter": "2.x-dev"
  },
  "minimum-stability": "dev",
  "prefer-stable": true
}
```

### Composer patches of the build root

The build root also declares 34 Composer patches on 23 packages (with `cweagans/composer-patches`), mostly small Drupal 12 fixes on top of the merge request branches above:

| Package | Patches |
|---|---|
| `drupal/addtoany` | 1 |
| `drupal/bootstrap_layout_builder` | 1 |
| `drupal/bootstrap_styles` | 1 |
| `drupal/core` | 1 |
| `drupal/csv_serialization` | 1 |
| `drupal/datalayer` | 2 |
| `drupal/entity_clone` | 1 |
| `drupal/focal_point` | 2 |
| `drupal/geolocation` | 1 |
| `drupal/image_widget_crop` | 3 |
| `drupal/layout_builder_blocks` | 2 |
| `drupal/layout_builder_restrictions` | 1 |
| `drupal/metatag` | 1 |
| `drupal/plugin` | 1 |
| `drupal/scheduler` | 1 |
| `drupal/schema_metatag` | 1 |
| `drupal/search_api` | 1 |
| `drupal/search_api_solr` | 2 |
| `drupal/simple_menu_icons` | 2 |
| `drupal/smart_date` | 2 |
| `drupal/svg_image` | 1 |
| `drupal/views_data_export` | 2 |
| `drupal/webform` | 3 |

The patch files and their `extra.patches` entries are public in [`patches/` of `yusaopeny-project` `main`](https://github.com/YCloudYUSA/yusaopeny-project/tree/main/patches). An existing site copies the files and the entries into its own root. Since 2026-12-09: `search_api` uses [merge request 178](https://git.drupalcode.org/project/search_api/-/merge_requests/178) of issue 3209441 as it stands (the patch of issue 3630149 is gone, 1.44.0 has it), and `focal_point` got a second patch (see Known issues).

---

## Known issues

Two findings of the first test wave on fresh installs and updated 11.4 database dumps are not fixed yet. They do not block the alpha.

- **Fixed (2026-12-09): Focal Point TypeError.** The branch of [merge request 67](https://git.drupalcode.org/project/focal_point/-/merge_requests/67) (issue 3634508) passed the strings of `explode()` to `FocalPointManager::saveCropEntity(float $x, float $y, ...)` under `strict_types`; a fresh `small_y` install ended with 1 media item. The root patch `patches/focal_point/cast-crop-arguments.patch` casts at the caller; a fresh install has 133 media items again.

1. **Layout Builder defaults page: one 500 after a database import.** The first open of `/admin/structure/types/manage/branch/display/full/layout` after an import fails with "Data too long for column `field_section_subtitle_value`": a generated sample value of 258 characters for the `lb_table` block against `max_length` 255. The next opens answer 200 (11.4 answers 200 at once). **Unknown:** whether the cause is the field setting or core's sample generator.
2. **simple_menu_icons: PHP warning.** `/admin/config/user-interface/navigation-block/discard-changes` prints "Undefined array key "category"" because the CSS item added by `simple_menu_icons_css_alter()` has no `category` key. Our patch adds only `aggregate_target`; the fix is to add `category` in the same patch.

### Alpha status of the packages

- **Core is a release candidate** (12.0.0-rc1), and Symfony 8.2.0-RC1, Drush 14.x-dev, `chi-teck/drupal-code-generator` 4.x-dev and `grasmash/yaml-cli` 4.x-dev are not stable releases either. Also pre-releases: `drupal/twig_tweak` 4.0.0-rc2, `drupal/ckeditor5_plugin_pack` and `drupal/ckeditor5_premium_features` 2.0.0-beta1, `drupal/responsive_favicons` 4.1.0-beta2.
- **23 packages come from merge request forks.** Until their maintainers merge and release, the branch can still change or be closed. One has already changed: the `field_group` merge request 150 was closed on 2026-12-07 and replaced by [merge request 160](https://git.drupalcode.org/project/field_group/-/merge_requests/160) (open); the root pins the commit of the old fork branch, which still exists. For three forks (`csv_serialization`, `protected_pages`, `addtoany`) the fork branch has moved ahead of the commit the root pins; the pinned commit is still part of the branch.
- **12 packages come from development branches**: the build requires the branch, not a tagged release.
- **Test coverage.** The checks recorded so far are fresh installs of the four presets and updates of 11.4 database dumps on local builds, plus browser test suites. The merge request branch packages were not tested one by one. **Unknown:** any run on a copy of a live site.

### Still to confirm before the release

- the `yusaopeny-project` tag (working name `5.0.0-alpha1`);
- Drupal 12.0.0 stable (this draft uses 12.0.0-rc1);
- whether the "other root entries" move into the profile;
- whether `composer update` needs `-W`;
- the two known issues above.

---

**Distribution change:** https://github.com/YCloudYUSA/yusaopeny/pull/388, https://github.com/YCloudYUSA/yusaopeny/pull/405. **Changelog:** https://github.com/YCloudYUSA/yusaopeny/compare/11.4.0.1...12.0.0.0-alpha1. **Previous release notes:** [#158](https://github.com/YCloudYUSA/yusaopeny_docs/issues/158) (11.4) and [#148](https://github.com/YCloudYUSA/yusaopeny_docs/issues/148) (11.3).
