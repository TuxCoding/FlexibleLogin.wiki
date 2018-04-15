# Welcome to the FlexibleLogin wiki!

## Language Templates

Here you can submit the languages files to help others with configuring their plugin. Just click new page and name the file like your language. Then copy-paste your config into it with the following format:

    FlexibleLogin version: XXX

    Contributor(s): XXXXX

    ***

    ```HOCON
    TEXT FILE
    ```

## Formatting

The text configuration format is the same as in every Minecraft server and client. This wiki site shows details about the specification: http://wiki.vg/Chat

### Styles

* bold 
* obfuscated
* strikethrough
* underline
* italic
* reset

### Colors

* black
* dark_blue
* dark_green
* dark_aqua
* dark_red
* dark_purple
* gold
* gray
* dark_gray
* blue
* green
* aqua
* red
* light_purple
* yellow
* white

### Events

#### Click events

* open_url
* run_command
* suggest_command
* change_page

#### Hover events

* show_text
* show_item
* show_entity

#### Shift click events

* insertion

## Examples:

### Multiple colors

Old format: `&2Use &b/login &6[Password] &2to login.`

```HOCON
message-key{
    extra=[
        {
            color="dark_green"
            text="Use "
        },
        {
            color=aqua
            text="/login "
        },
        {
            color=gold
            text="[Password] "
        },
        {
            color="dark_green"
            text="to login."
        }
    ]
    text=""
}
```

### Bold styles

Old format `&2&lAuto logged in`

```HOCON
ipAutoLogin {
    color="dark_green"
    text="Auto logged in"
    bold="true"
}
```

### Events

#### Click

```HOCON
notLoggedIn {
    clickEvent {
        action="suggest_command"
        value="/login "
    }
    color="dark_red"
    text="Not logged in. Type /login to login in"
}
```

#### Hover

```HOCON
keyGenerated {
    color=yellow
    extra=[
        {
            text="SecretKey generated: "
        }
    ]
    hoverEvent {
        action="show_text"
        value {
            color="dark_green"
            text="Representation: Base32 \nHashFunction: HmacSHA512 \nDigits: 6 \nWindow size: 3 \nTime frame: 1000000ms"
        }
    }
    text=""
}
```

#### Shift click

```HOCON
example {
    text: "Herobrine",
    clickEvent: {
        action: "suggest_command",
        value: "/msg Herobrine "
    },
    insertion: "Herobrine"
}
```
