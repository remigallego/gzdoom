# Mappings are edited outside the game, in a browser Mapping Editor

The Mapping File is the single source of truth. The "menu" for configuring it is a local browser page (the Mapping Editor) that reads and writes that file and launches a Run, built after core playback works. GZDoom's own option menus are deliberately not used: they offer only lists and sliders, while an Action is a composition of Primitives with parameters, which they cannot express.
