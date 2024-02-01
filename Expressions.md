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

(from RGM) To get filename:
`{TransportManager:default.player.activeLayers[1].module.video.video_file.description:s}` where default is your Transport name and activeLayers[1] is the 0-based index of the layer you wish to access. This one sucks as you need to place your "playback" layer in a specific place to dynamically read it.


To get current cue / section names:
`{osc:d3.showcontrol.sectionhint:s}`

To display text of osc string:
`{osc:d3.path.var:s}`
