How to create an icon style?

In order to facilitate the customization of the project, a functionality was developed that allows the creation of personalized icons more easily and without direct integration with the project code.

All functionality is concentrated in the <code>icons.json</code> file located at <code>./resources/icons/</code>.

See more details about the JSON structure [here](https://www.w3schools.com/js/js_json_syntax.asp).

The file contains 3 main nodes, namely **names**, **hostgroups** and **styles**, at this point we will focus on the node called **styles**, it is this node that contains the definition of the styles, all the keys contained in that node represent the name of a style, by default these are the styles that have already been defined: marker_retro, marker_shadow, marker_border, wifi_border_dark, wifi_border_light, router_border_dark, router_border_light.

They all follow the same **definition pattern**, so that they are valid.

## Basic
### Definition
To create a new style it is necessary to create a new node within 'styles' following this format:

```js
"NEW_STYLE": {
    "grey": {
        "iconUrl": "IMAGE_URL",
        "iconSize": [WIDTH, HEIGHT]
    },
    "green": {
        "iconUrl": "IMAGE_URL",
        "iconSize": [WIDTH, HEIGHT]
    },
    "yellow": {
        "iconUrl": "IMAGE_URL",
        "iconSize": [WIDTH, HEIGHT]
    },
    "orange": {
        "iconUrl": "IMAGE_URL",
        "iconSize": [WIDTH, HEIGHT]
    },
    "red": {
        "iconUrl": "IMAGE_URL",
        "iconSize": [WIDTH, HEIGHT]
    }
},
```
You must always start with the style name (the use of the [snake case](https://en.wikipedia.org/wiki/Snake_case) pattern is encouraged) and then the definition of all colors, each color represents a status:
* Gray = Unknown;
* Green = Up;
* Yellow = Warning;
* Orange = Critical;
* Red = Down;

All colors must be defined, for the style to work correctly.

### Image URL

By default the project assumes that the images are contained in a folder within <code>./resources/icons/styles/</code>, it is recommended that within that folder a new folder be created with the name of the style and that its icons be grouped within it, this way how the URL to be informed in JSON must be the relative path from the <code>./resources/icons/styles/</code> folder, so when:
```
"iconURL": "new_style/Grey.png",
```
Then the full URL generated will be: **./resources/icons/styles/new_style/Grey.png**

### Use

Once this definition has been successfully completed*, just enter the name of the new style in the configuration file.

```PHP
'default_icon_style' => "NEW_STYLE",
```

<sup>* On this website [jsonformatter](https://jsonformatter.curiousconcept.com/) you can check if the file remains a valid JSON after the modifications! </sup>

## Advanced
### Additional parameters
By default having the width and height (iconSize) the project will automatically calculate the information related to the alignment of the icon (iconAnchor) and position of the pop-up (popupAnchor) following these rules:

* Icon alignment (iconAnchor): **[WIDTH/2, (HEIGHT-1)]**, so the icon is positioned above the point defined on the map;
* Pop-up position (popupAnchor): **[0, -(HEIGHT-1)]**, this parameter starts from the point defined in the icon's alignment, so the pop-up is positioned above the icon;

But if necessary you can override these definitions, just add the parameters within the definition of each color.

While the default values ​​generated for when only iconSize is defined:
```
"NEW_STYLE": {
    "grey": {
        "iconUrl": "new_style/Green.png",
        "iconSize": [29, 43]
    },
    ...
```
They would be, for **iconAnchor** = [14, 44] and **popupAnchor** = [0, -44];

To override, it would be enough to define these parameters within the color number, as follows:
```
"NEW_STYLE": {
    "grey": {
        "iconUrl": "new_style/Green.png",
        "iconSize": [29, 43],
        "iconAnchor": [20, 40],
        "popupAnchor": [0, -5]
    },
    ...
```

This would override the pre-calculated default values ​​and the reported ones would be used!

### Dynamic icons.

Since version v2.0.1 it is possible to define dynamic icons based on the name or hostgroup of the hosts, thus allowing the use of more than one type of icon at the same time.

Within the same file you will find the `names` and `hostgroups` nodes, through which dynamic definitions can be made.

**Expected structure**

Both nodes have the same expected structure:

Where the key will be the name of a style, being able to give one of the pre-existing or customized styles, the value will be the exact name of a host or a hostgroup (each in its own node).

```json
    "names": {
        "pre_existing_style_name": "Name of host"
    },
    
    "hostgroups": {
        "custom_style_name": "Name of hostgroup",
    },
```

It is also possible to map multiple host names or hostgroups to each style using array notation `["value1", "value2"]`:
```json
    "names": {
        "pre_existing_style_name": ["Name of host", "Name of other host"]
    }
```

**Real life usage example:**

Let's say I have 5 hostgroups in the settings, namely: `servers-xyz`, `routers-a`, `routers-b`, `hotspot-d` and another one (of irreverent name for the example).

And one of the hosts in the servers hostgroup has the name `Main-server`.

Based on that, let's say I want to display each one with its specific icon style, as below:

| Name                    | Style              |
|-------------------------|--------------------|
| `servers-xyz` hostgroup | server             |
| `Main-server` host name | server_border_dark |
| `routers-a` hostgroup   | router             |
| `routers-a` hostgroup   | router             |
| `hostspot-d` hostgroup  | wifi               |

In this case, the nodes would look like this:
```json
    "names": {
        "server_border_dark": "Main-server"
    },
    
    "hostgroups": {
        "server": "servers-xyz",
        "router": ["routers-a", "routers-b"],
        "wifi": "hotspot-d",
    },
```
With this configuration each hostgroup would display its own icon, and the `Main-server` host would be the only one with a different icon within the `servers-xyz` hostgroup because it has a name-based setting that overrides the hostgroup's style.

Also note that there are two groups for routers and these were mapped using array notation passing the name of the two groups.

All groups and hosts that do not have a configuration defined here will display the default icon defined in the configuration file, like the fifth unnamed group in our example.

***

_João Carlos._

[Veja aqui](https://github.com/jocafamaka/nagmapReborn/wiki/Como-criar-um-estilo-de-%C3%ADcone%3F) em Português.