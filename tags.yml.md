The tags.yml is used to configure all the tags within the plugin, this is where all the options are defined for each tag. 

(Note: `This file will not work if you are using mysql to save tag data`)

### Config Options
| Option        | Description | Example | Optional |
| -             | -           | -       | -        |
| `name`        | This is the display name for the tag | `name: Example` | Yes |
| `tag`         | This is the text that will be displayed and formatted when the tag placeholder. You can use PlaceholderAPI Placeholders & Oraxen Glyphs in this tag and they will be automatically formatted| `tag: &f<&#00B4DB&lExample&f>` | No |
| `description` | This is the multi-line description for a tag. This can be used in a gui with the `%description%` placeholder, You can use a string list for this option or a regular string. | `description: 'None'` | Yes |
| `permission` | This is the permission required to use the tag, if empty the default will be `eternaltags.tag.<id>` | `permission: tags.example` | Yes | 
| `icon` | This is the display material for this item in particular | `icon: OAK_SIGN` | Yes |
| `order` | This is the custom order for the icon in the gui, Requires `CUSTOM` sort-type, configured in the GUIs. Custom tags are ordered lowest to highest | `icon: 1` | Yes |

### Working Example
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