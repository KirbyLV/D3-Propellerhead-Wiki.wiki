Propellerheads to fill this out

# Sources for Expressions:
`self`

An easy way to find an example of the expression formatting is to alt+drag an attribute to the "text" parameter of a Text Module.

### Objects
General formatting would be `type:objectName.property`

For example:

`screen:screenname`

List of Objects:

any object in the "Track", "Stage", "Transport", or "Device" panels

`ledscreen`

`machine`

`module`

`OscDevice`

`screen`

`track`

`TransportManager`



### Devices

# Functions Allowed in Expressions:

[Math Expressions](https://help.disguise.one/en/Content/Configuring/Expressions/Math-Expressions.htm)

# Expression Examples:
* Note that _any_ spaces in an object name need the spaces replaced with underscores

* Enclose the entire expression in {} in order to have the expression return the evaluated value rather than the expression itself.

### **Simple call to a specific layer**

`{module:myVideoLayer._xxx_:s}`


### **Dynamic call to get current filename from a layer:**

`{TransportManager:default.player.activeLayers[1].module.video.video_file.description:s}`

`TransportManager` = Object type

`default` = name of specific object

`player` = attribute of _default_

`activeLayers[1]` = attribute of _player_, referencing an item in a zero-based list

`module` = attribute of the called layer

`video` = attribute of _module_. Not all module types would necessarily have this type of attribute

`video_file` = attribute of _video_. May return none.

`description` = shortest version of the name of _video_file_

`:s` = return data in string format


### **To get current cue / section names:**

`{osc:d3.showcontrol.sectionhint:s}`


### **To display text of osc string:**
`{osc:d3.path.var:s}`
