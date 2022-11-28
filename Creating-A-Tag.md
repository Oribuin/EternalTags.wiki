## How to create a tag

You have two different options to use when creating a tag, the first and most common option is through the tags.yml, this is the most efficient way to create many tags at once.

### tags.yml 
| Option        | Description | Example | Optional |
| -             | -           | -       | -        |
| `name`        | This is the display name for the tag | `name: Example` | Yes |
| `tag`         | This is the text that will be displayed and formatted when the tag placeholder. You can use PlaceholderAPI Placeholders & Oraxen Glyphs in this tag and they will be automatically formatted| `tag: &f<&#00B4DB&lExample&f>` | No |
| `description` | This is the multi-line description for a tag. This can be used in a gui with the `%description%` placeholder, You can use a string list for this option or a regular string. | `description: 'None'` | Yes |
| `permission` | This is the permission required to use the tag, if empty the default will be `eternaltags.tag.<id>` | `permission: tags.example` | Yes | 
| `icon` | This is the display material for this item in particular | `icon: OAK_SIGN` | Yes |
| `order` | This is the custom order for the icon in the gui, Requires `CUSTOM` sort-type, configured in the GUIs. Custom tags are ordered lowest to highest | `icon: 1` | Yes |

Here is an example of how this is written in the config.
```yml
tags:
  example-tag: # The technical id, this is how we differentitate each tag..
    name: 'Example'
    tag: '&f<&#00B4DB&lExample&f>'
    description: 
      - 'Line #1'
      - 'Line #2'
    permission: 'tags.example'
    icon: 'OAK_SIGN'
    order: 1
```

***

### Create Command
To create a tag in-game, You can use the command `/tags create <id> <tag>`, This tag will be assigned all the default values for a tag, This tag can be further modified using the `/tags edit <tag> <option> <value>

