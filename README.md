# Composer-enabled Drupal template

This is Pantheon's recommended starting point for forking new [Drupal](https://www.drupal.org/) upstreams
that work with the Platform's Integrated Composer build process. It is also the
Platform's standard Drupal 9 upstream.

Unlike with earlier Pantheon upstreams, files such as Drupal Core that you are
unlikely to adjust while building sites are not in the main branch of the 
repository. Instead, they are referenced as dependencies that are installed by
Composer.

For more information and detailed installation guides, please visit the
Integrated Composer Pantheon documentation: https://pantheon.io/docs/integrated-composer

## Patches

Define project patches in `composer.patches.json` using Composer Patches'
[`patches` format](https://docs.cweagans.net/composer-patches/usage/defining-patches/).
Local patch paths are relative to the project root; keep local patch files in
`patches/`. Avoid using dynamically generated pull or merge request patch URLs:
download and commit the patch file instead.

After adding, changing, or removing a patch definition, run
`ddev composer patches-relock` and commit the resulting `patches.lock.json`
along with the definition and any local patch files. On an existing installation,
use `ddev composer patches-repatch` to reinstall patched dependencies. This
deletes and reinstalls those dependencies, so save any changes in them first.
When removing a patch, reinstall the affected dependency to remove the old
patch; see the [recommended workflows](https://docs.cweagans.net/composer-patches/usage/recommended-workflows/).
Fresh installations apply the locked patches during `ddev composer install`.

## Contributing

Contributions are welcome in the form of GitHub pull requests. However, the
`pantheon-upstreams/drupal-composer-managed` repository is a mirror that does not
directly accept pull requests.

Instead, to propose a change, please fork [pantheon-systems/drupal-composer-managed](https://github.com/pantheon-systems/drupal-composer-managed)
and submit a PR to that repository.
