# ContextKeeper

Prevent resources from being saved in the wrong context.

### Requirements

* MODX Revolution 2.8+
* PHP 7.2+

### Features

This MODX extra is useful when a manager user can see more contexts and their
resources than the user is allowed to edit.

* Check for writable contexts in system/usergroup/user settings.
* Disallow saving resources in not writable contexts.
* Disallow deleting resources in not writable contexts.
* Disallow moving resources from/in/to not writable contexts.
* Disallow publishing and unpublishing resources in not writable contexts.
* Move duplicated resources to the first writable context.
* Move duplicated Babel resources to the first writable context.

### License

The project is licensed under the [GPLv2 license](https://github.com/Jako/ContextKeeper/blob/master/LICENSE.md).

### Translations [![Default Lexicon](https://hosted.weblate.org/widget/modx-extras/contextkeeper/standard/svg-badge.svg)](https://hosted.weblate.org/projects/modx-extras/contextkeeper/)

Translations of the package can be made for the [Default Lexicon](https://hosted.weblate.org/projects/modx-extras/contextkeeper/standard/) and the [System Setting Lexicon](https://hosted.weblate.org/projects/modx-extras/contextkeeper/system-settings/)

