```yaml
# Make the triggers more accurate but the performance may be slightly worse
deep-trigger: false

# When enabled, the player can still see his chat, but others will see the converted one
silent-mode: false

# The list of Preprocessor
preprocessor-list:
- StripColor

# The list of Trigger
trigger-list:
- 'word: test1'
- 'word: test2'
- 'regex: [-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)'

# The list of Converter
converter-list:
- Hastebin
```