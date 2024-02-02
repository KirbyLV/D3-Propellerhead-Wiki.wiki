Propellerheads to fill this out

# Sources for Expressions:
`self`

### Objects
General formatting would be `type:objectName.property`

For example:

`screen:screenname`

List of Objects:

### Devices

# Functions Allowed in Expressions:


# Expression Examples:

**Dynamic call to get current filename from a layer:**
`{TransportManager:default.player.activeLayers[1].module.video.video_file.description:s}`

Enclose the entire expression in {} in order to have the expression return the evaluated value rather than the expression itself.
_TransportManager_ = Object type
_default_ = name of specific object
_player_ = attribute of _default_
_activeLayers[1]_ = attribute of _player_, referencing an item in a zero-based list
_module_ = attribute of the called layer
_video_ = attribute of _module_. Not all module types would necessarily have this type of attribute
_video_file_ = attribute of _video_. May return none.
_description_ = shortest version of the name of _video_file_
_:s_ = return data in string format


To get current cue / section names:
`{osc:d3.showcontrol.sectionhint:s}`

To display text of osc string:
`{osc:d3.path.var:s}`
