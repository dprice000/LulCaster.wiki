The goal of this document is to explain the basics of how to interact with the LulCaster UI.

## Game Presets
A game preset consists of a preset name and a process name. The preset name is just a name used to help the user find their presets. The process name is extremely sensitive and must be the name of the process found in the Task Manager(Ctrl+Shift+Esc).

## Importing/Exporting Regions
To allow presets to be easier to share, You can save off a copy of your preset and send it to a friend. To do this click the "File->Presets->Import/Export". 

### Importing
To import you will be asked for a new preset name in order to allow the user to give it their own unique name.

### Exporting
To Export, a preset must be selected. The user will then be asked where the file should be saved.

## Screen Regions
Screen regions identify locations on the LulCaster screen feed to scrap text. This is used to configure LulCaster to scrap things like "Kill Feeds", "Spell Indicator", "Viewer Shoutout Text".

### Configuring Screen Region
After creating a region you can select a region of the screen feed by click on the screen feed and dragging your mouse. This will draw a rectangle in the region you selected.

## Triggers
Triggers are used to configure conditions that must be met to play a sound. One of the most basic forms of this is "Text Parse". A trigger is made up of a **Type**, **Condition**, **File Path**.

!!! For efficiency purposes, it is best to group more triggers under a single region instead of created new regions for a single trigger. This is because LulCaster can reuse the image allocated for that particular region instead of initiate a new image copy.

### Trigger Type
Trigger types determine what conditions are available.

Currently, the only trigger type that is in the works is the "Text" Trigger, which parses the text found in a region and looks for the text defined.

#### Future Trigger Types
In the future these triggers can be expanded to handle:
* **Color** - where a sound is played if color is found.
* **Incrementing Number** - Play a sound when a number is incremented
* **Number Threshold** - Play a sound when a number is above or below a threshold
