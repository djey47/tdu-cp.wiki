# Disable all plugins at once
_From TDUF 1.12.0_

A solution for low-spec machines, encountering slowdowns with Database Editor. Disabling plugins will keep basic features.

To do so, edit global settings file: **documents and settings\username\.tduf\tduf.properties** and add line:
`tduf.editor.plugins.enabled=false`

, then restart application.

To make plugins enabled, simply change previous line: `tduf.editor.plugins.enabled=true`

, then restart application.
