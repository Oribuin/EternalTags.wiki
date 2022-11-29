## Introduction
The most common use for EternalTags is a cosmetic item displayed in the chat, Here are several chat plugins that we know are supported using EternalTags.

### RoseChat
This is the personal recommendation above all other chat plugins due to the simplicity and the flexibility. [Here](https://github.com/Rosewood-Development/RoseChat/) is the link to the resource

https://github.com/Rosewood-Development/RoseChat/wiki/

**Add this into your custom-placeholders.yml**
```yml
tag-prefix:
  text:
    default: '%eternaltags_tag_stripped%' #RoseChat formats tags using the exact same methods
  hover:
    default:
      - ' &f| &7Click to change your'
      - ' &f| &7active tag to %eternaltags_tag_id%'
  click:
    default:
      action: RUN_COMMAND
      value: '/eternaltags set %eternaltags_tag_id%'
``` 
**Set this in your channels.yml, You can add the {tag-prefix} placeholder in any channel** 
```yml
global:
  default: true
  visible-anywhere: true
  format: '{tag-prefix} {player}{separator}{message}'
```

### DeluxeChat
Note: This project is abandoned and may not support the RGB Tags well, We recommend using ChatChat over this project.

https://wiki.helpch.at/clips-plugins/deluxechat

```yml
formats:
  default:
    priority: 2147483647
    channel: ''
    prefix: '%eternaltags_tag% '
    name_color: '&b'
    name: '%player_name%'
    suffix: '&7»'
    chat_color: '&f'
```

## ChatChat
**This is the __free__ deluxe chat replacement, This plugin uses MiniMessage to format all messages so there may be compatibility issues, Tags may have to be formatted in MiniMessage, If you are a DeluxeChat user, this plugin will be the most familiar to you**

https://wiki.helpch.at/helpchat-plugins/chatchat/

```yaml
default-format: 'default'
formats:
  default:
    priority: 2
    parts:
      tag:
        - '%eternaltags_tag%'
      name:
        - '%player_displayname%'
      message:
        - '<message>'   
```

### EssentialsXChat

Essentials does **not** support PlaceholderAPI within the plugin itself, to use PAPI Placeholders inside Essentials, You will need to download [ChatInjector](https://www.spigotmc.org/resources/chatinjector-1-13.81201/), Make sure you download the version that supports 1.16+ or you will come across problems.

All Placeholders in EssentialsXChat will use `{`placeholder`}` instead of the typical `%`placeholder`%`.
```yaml
format: '{eternaltags_tag} {DISPLAYNAME} : {MESSAGE}'
```

### VentureChat
https://www.spigotmc.org/wiki/venturechat-wiki/
```yaml
Channels:
  Global:
    format: "%eternaltags_tag% &b{player_displayname} &7» &f"
```