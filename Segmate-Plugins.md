# Segmate Plugins

Segmate provides a simple plugin architecture.

## Installing Plugins
Plugins are installed by copying a plugin folder to `$XDG_DATA_HOME/segmate/plugins` (which is most likely `~/.local/share/segmate/plugins`) on Linux, or `%appdata%/segmate/plugins` on Windows.

## Removing Plugins
Just remove the plugin folder.

## Example Plugin
Lets build an example plugin. First, create a folder `ExamplePlugin`. A plugin consists of a `plugin.json` and a module that has a class that inherits from `Plugin`. Hence, inside of `ExamplePlugin` create 'plugin.json':
```
{
    "name": "Example Plugin",
    "module": "plugin",
    "class": "ExamplePluginTool"
}
```
Then, create a corresponding `plugin.py` module that contains:
```
from segmate.api import Plugin
from segmate.api.widgets import (
    Inspector,
    Button
)


class ExamplePluginTool(Plugin):

    def on_create(self):
        self.click_counter = 0 

    def on_show(self):
        self.send_status_message("Showing example plugin...")
     
    def on_show_widget(self):
        return ExampleInspector(self.button_click)

    def button_click(self):
        self.click_counter += 1
        self.send_status_message(f"Button clicked {self.click_counter} times!")


class ExampleInspector(Inspector):

    def __init__(self, button_cb):
        super().__init__("Example Plugin")
        self.add_widget(Button("Click!", button_cb))
```
This creates a plugin that includes a very simple inspector widget with a button. Clicking the button increases a counter and shows a status message in the bottom left corner.

### Dependencies
If your plugin needs additional dependencies that are not included in the standard Segmate install, you can specify them in the `plugin.json` file, by adding an list with dependencies, e.g.:
```
{
    "name": "Example Plugin",
    "module": "plugin",
    "class": "ExamplePluginTool",
    "dependencies": ["torch"]
}
```
Segmate automatically installs the missing dependencies on the next start. Dependencies are installed into the virtual environment to keep the system clean. This does not require root privileges.