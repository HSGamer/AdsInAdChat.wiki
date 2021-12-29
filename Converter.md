# Info
* A converter is a processor that converts the triggered text to all sort of things
# Types of Converter
## Text Changer
* **Format**: `changer: <text>`
* This will return the input with the `<text>`
* You can use some placeholders for this:
  * `{text}` for the input
  * `{player}` for the player name
* Example: `changer: Read this from {player}: {text}`
## Pattern Replacer
* **Format**: `replacer: <regex> --> <replace>`
* This will replace the parts that match the `<regex>` to the `<replace>`
* Example: `replacer: \w --> \*`
## Death Hole
* **Format**: `deathhole`
* This will remove the input, and simply return nothing
## Cutt.ly
* **Format**: `cuttly: <key>`
* This will wrap the input into a cutt.ly link
* How to get the `<key>`: [Tutorial](https://thebyteseffect.com/posts/how-to-get-cuttly-api-key/)
## Hastebin
* **Format**: `hastebin` or `hastebin: <user agent>`
* This will wrap the input into a Hastebin link
* You can add a user agent in case Hastebin blocks the default one because of rate limit
## Adfoc.us
* **Format**: `adfocus: <key>`
* This will wrap the input into a adfoc.us link
* The `<key>` is the access token of the API key of your Adfoc.us account
