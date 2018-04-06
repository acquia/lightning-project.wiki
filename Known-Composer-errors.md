## I ran `composer update` and I got...

### Your requirements could not be resolved to an installable set of packages.

***

`acquia/lightning_dev dev-8.x-1.x requires drupal/drupal-extension ^3.4.0 -> satisfiable by drupal/drupal-extension[3.4.x-dev].`

**What's happening here?**

Your composer.json probably has a requirement like this: `drupal/drupal-extension:~3.3.0`, and it _also_ has a requirement like `acquia/lightning_dev:dev-8.x-1.x`. This combination is creating a version conflict.

**What should I do?**

You have a few options (choose one):
1. Remove the dependency on acquia/lightning_dev (`composer remove --dev acquia/lightning_dev`). This package contains special developer tools used by the Lightning team, so if you are not actually contributing to Lightning, removing it is probably the preferred option.
2. Remove the dependency on drupal/drupal-extension; it will be brought in by acquia/lightning_dev, which also requires it (`composer remove --dev drupal/drupal-extension`).
3. Change your constraint for drupal/drupal-extension to make it compatible with acquia/lightning-dev's (`composer require --dev drupal/drupal-extension:^3.4.0`).