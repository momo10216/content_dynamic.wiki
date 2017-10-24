This Joomla plugin enables to put up some dynamic JSON informations into your content.

# How to use this plugin in an article?
Follow these steps:
* Download the current version as ZIP from here.
* Install the ZIP at your Joomla site (Administrator - Extension)
* Enable the  plugin (Administrator - Extension - Plugins)
* Put the following text into a new or existing article: `{date format=[Y]}` will add the current year.

# How to use this plugin in a module (Custom HTML)?
* Add new module (Customized HTML)
* Set options "Prepare content" = Yes
* Now you can use any plugins installed

# Supported tags
| Tag | Parameter | Description |
|:----|:----------|:------------|
| date  | format (optional)  | Will add current date/time with special format (see PHP date).  |

# Examples
## Current year (good for copyright notes)
    {date format=[Y]}
## Current date using the European date format
    {date format=[d.m.Y]}