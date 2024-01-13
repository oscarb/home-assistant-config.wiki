# The many ways of Home Assistant

## Aliases

* Groups
* Scripts
* Templates
* Input variables
* YAML [anchors](https://github.com/thomasloven/hass-config/blob/a38914e19151540ca1d5692afe41ad64bd4d010d/packages/coffeemaker.yaml#L4)

## Choose, if-them, variables 

**Case**
I want to turn on or off lights depending on the button pressed on a remote

### Solutions

* Trigger IDs
* Choose
* If-then
* Set variables

## Don't repeat yourself

* Scripts
* Blueprints
* YAML [anchors](https://github.com/thomasloven/hass-config/wiki/Misc-tricks)
* Jinja2 [macros](https://www.home-assistant.io/blog/2023/04/05/release-20234/#macros-for-your-templates) ([docs](https://www.home-assistant.io/docs/configuration/templating/#reusing-templates))

## Extending Home Assistant 

* Custom components
* Python scripts
* AppDaemon
* PyScript
* NodeRED