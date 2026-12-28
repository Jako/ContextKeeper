## How it works

This MODX extra checks the context key of a resource against a comma-separated
list in the `contextkeeper.writable_contexts` system/usergroup/user setting. A
resource can only be saved, deleted, moved, published or unpublished in a
writable context. In other contexts the save and delete buttons of the resource
are disabled. If a resource is duplicated in a not writable context, it is moved
to the root of the first writable context. The MODX extra also moves resources
duplicated with Babel.

If `contextkeeper.writable_contexts` is empty, nothing is restricted. Enable
`contextkeeper.check_empty` to treat all contexts as not writable in that case.

That way non-writable contexts can remain visible for all users, while they are
unable to edit the content.

### Blocked publishing and unpublishing in the resource tree

MODX informs the extra only after a resource has been published or unpublished,
so a blocked action is reverted afterwards. Not every value can be restored:

* After a blocked unpublish, the resource is published again, but the original
  publisher and publishing date are lost. The publishing date is set to the time
  of the attempt.
* The scheduled publishing and unpublishing dates are removed by a blocked
  unpublish, and can be removed by a blocked publish.

## System Settings

ContextKeeper uses the following system settings in the namespace `contextkeeper`:

| Key                                    | Name                     | Description                                                                                            | Default |
|----------------------------------------|--------------------------|--------------------------------------------------------------------------------------------------------|---------|
| contextkeeper.check_empty              | Check Empty              | Test the write restriction even if the system/usergroup/user setting `writable_contexts` is empty. | No      |
| contextkeeper.debug                    | Debug                    | Log debug information in the MODX error log.                                                           | No      |
| contextkeeper.disable_duplicate_button | Disable Duplicate Button | Disable the duplicate button in resources of not writable contexts.                                    | No      |
| contextkeeper.writable_contexts        | Writable Contexts        | Comma-separated list of keys of writable contexts.                                                     | -       |

As always, these system settings can be overridden by user group and user
settings. Therefore, user group and user specific restrictions are possible.
