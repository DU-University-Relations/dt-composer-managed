# Project guidance

## Project overview

- This repository is a custom Pantheon Upstream used to create websites for the University of Denver.
- The project currently uses Drupal 11 and Pantheon's Integrated Composer workflow.
- Use DDEV for local development. The current DDEV configuration specifies PHP 8.4, MariaDB 11.8, and Node.js 24.

## Working in this repository

- Manage PHP dependencies with Composer and keep any affected lock files consistent when changing dependencies.
- Drupal core, contributed packages, and installed Composer dependencies are generated or installed artifacts; do not edit files under `web/core`, `web/modules/contrib`, `web/themes/contrib`, or `vendor` directly.
- Define project patches in `composer.patches.json`, not `composer.json`. Regenerate and commit `patches.lock.json` when patch definitions change; see the README for the patch workflow.
- Composer installer paths for custom Drupal modules, profiles, and themes are `web/modules/custom`, `web/profiles/custom`, and `web/themes/custom`.
- Keep upstream-specific configuration and scripts in `upstream-configuration/`.
- Project documentation belongs under `docs/`; update relevant documentation when changing documented behavior.
- Prefer DDEV commands for local Composer and Drush work (for example, `ddev composer install` and `ddev drush status`).
- Before finishing, run the narrowest relevant validation available for the change and report any validation that could not be run.
