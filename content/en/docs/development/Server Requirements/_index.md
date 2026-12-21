---
title: Server Requirements
---

If you need to prepare server for the YMCA Website Services instance, here below you should find all needed software to meet its requirements.

## System Requirements

### For Drupal 12 (12.0.0.0 alpha releases)

- **Drupal**: 12.0.x
- **PHP**: 8.5 (recommended 8.5.13), compiled with argon2 support for password hashing
- **Composer**: 2.1 or higher
- **Database**:
  - MySQL 8.0+ OR
  - MariaDB 10.11+
- **Web Server**:
  - Apache 2.4.7+ with `mod_rewrite` and `mod_headers` OR
  - Nginx
- **Operating System**: Linux-based OS

A site moves to Drupal 12 from YMCA Website Services 11.5.0.0 only. See the [important versions for the upgrade path]({{< relref "Important-versions-for-upgrade-path" >}}).

### For Drupal 11 (Current Stable Version)

- **Drupal**: 11.5.x (as of YMCA Website Services 11.5.0.0)
- **PHP**: 8.3 or higher (8.4 and 8.5 supported)
- **Composer**: 2.0 or higher
- **Database**:
  - MySQL 8.0+ OR
  - MariaDB 10.6+
- **Web Server**:
  - Apache 2.4+ OR
  - Nginx 1.18+
- **Operating System**: Linux-based OS (Ubuntu LTS 20.04+ recommended)

For detailed requirements, see the [official Drupal system requirements](https://www.drupal.org/docs/system-requirements).

### Required PHP Modules

  - php8.3 (or higher)
  - php8.3-cli
  - php8.3-common
  - php8.3-curl
  - php8.3-dev
  - php8.3-fpm (for Nginx)
  - php8.3-gd (**must include AVIF support** - required as of 11.3.1.0)
  - php8.3-mysql
  - php8.3-xml
  - php8.3-mbstring
  - php8.3-soap
  - php8.3-zip

### Optional but Recommended

- **Cache**: Memcached or Redis for improved performance
- **Search**: Apache SOLR 8.x for advanced search functionality
- **HTTP Cache**: Varnish or Nginx reverse proxy for high-traffic sites
- **Development Tools**:
  - Docker (recommended for local development via DDEV)
  - Ansible (for server provisioning)

## Development Environments

**Recommended**: [DDEV](https://ddev.com/) (Docker-based development environment)

**Alternatives**:
- Manual installation following the [installation guide](https://github.com/YCloudYUSA/yusaopeny-project#installation)

## Version-Specific Requirements

### Drupal 12 (Alpha)

- **PHP**: 8.5 only, with argon2 support
- **MySQL**: 8.0+ or MariaDB 10.11+ (MariaDB 10.6 is no longer enough)
- **Upgrade from**: YMCA Website Services 11.5.0.0

### Drupal 11 (Stable)

- **PHP**: 8.3 or higher (8.4 and 8.5 supported)
- **MySQL**: 8.0+ or MariaDB 10.6+
- **GD with AVIF support** required as of 11.3.1.0
- See [Drupal 11 Migration Guide](../drupal-11-migration/)

### Drupal 10

- **PHP**: 8.1 or higher
- **MySQL**: 5.7.8+ or MariaDB 10.3.7+
- See [Drupal 10 upgrade guide](../drupal-10-update/)
- **Support ended**: December 9, 2026

### Drupal 9 (End of Life)

- **PHP**: 7.3 or higher (8.0+ recommended)
- **MySQL**: 5.5.3+ or MariaDB 10.1.0+
- See [Drupal 9 to 10 upgrade guide](../upgrade_use_case_drupal_9_drupal_10_1/)
