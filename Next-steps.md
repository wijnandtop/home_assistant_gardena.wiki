This plugin is a bit outdated, decent support for Gardena Smart within HASS would be great.
This page is to discuss options.

Existing implementations:

* Mine (python module and hass component) - https://github.com/wijnandtop/home_assistant_gardena
  * not using the official API - but reversed engineered the api used before the official API got published.

* GRM - (python module and a -non accepted- mr towards homeassistant) - https://github.com/grm/py-smart-gardena
  * Using official API

Options:
1. gradually upgrade Mine
   [] Fix issues #17
   [] Publish using HACS #12
   [] Verify implementation of irrigation controller
   [] Use official API #9

2. Pick up the work of @grm
   [] Fork his hass component (https://github.com/grm/home-assistant/tree/feature/smart_gardena/homeassistant/components/gardena ) and make it a HACS module
   [] Continue the work of pushing the feature towards HASS.

Who has an opinion and want to help out.


