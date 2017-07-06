t-ui supports colors in hexadecimal representations ("\#aarrggbb") and several string representations.

## Hexadecimal

\#aarrggbb

- the character "#" is needed: if you don't include it, you will notice unexpected behaviors
- "aa" represents the alpha channel, the transparency. "00" means "completely transparent", "FF" means "fully opaque". So, "88" means "~50% transparent"
- "rr" represents the red color
- "gg" represents the green color
- "bb" represents the blue color

## String

You can use those string that represents simplified colors, which worked without problem: 
- red
- blue
- green
- black
- white
- gray
- cyan
- magenta
- yellow
- lightgray
- darkgray
- grey
- lightgrey
- darkgrey
- aqua FF00FFFF
- fuchsia
- lime
- maroon
- navy
- olive
- purple
- silver
- teal

```json
   #990000
```

- ![#FF00FFFF](https://placehold.it/15/FF00FFFF/000000?text=+) aqua