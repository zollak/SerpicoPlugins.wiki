# Plugin Structure

## plugin.json - Description File (Required)
A plugin.json file is the only requirement for a plugin. The following is an example plugin.json:
```
{
  "name": "TestPlugin",
  "description": "Test Plugin is a test.",
  "link": "/TestPlugin/hello",
  "enabled": false,
  "report_view": false,
  "admin_view": false
}
```

The values above are:

> _Name_: Name of the plugin, cannot contain spaces.

> _Description_: Describes the function of the plugin.

> _link_: The main page of the plugin, linked from the plugin list page.

> _enabled_: If the plugin is enabled or not.

> _report_view_: Should the plugin be accessible in reports.

> _admin_view_: Should the plugin be accessible from the administration menu.

## Views

Plugins can have their own views and pages written using HAML. The view should describe what the pages of the plug-in look like. To add views:

1. Create a view directory

2. Add the proper routes in routes.rb

See [example](https://github.com/zollak/SerpicoPlugins/tree/master/TestPlugin/views).

## Routes

Plugins can have their own routes. Routes add functionality written in Ruby.

## Setup.sh

Plugins can have prerequisites to install. These commands should be added as setup.sh. This can include Gems or other repositories.

## Example plugins

[TestPlugin](https://github.com/zollak/SerpicoPlugins/tree/master/TestPlugin) - The most basic plugin example.

[ExtraFindings](https://github.com/zollak/SerpicoPlugins/tree/master/ExtraFindings) - A more complicated example to include other findings.
