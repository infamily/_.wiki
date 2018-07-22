```yaml
aliases:
    en:
        - key press
    lt:
        - klavišo paspaudimas
    cn:
        - 按键
descriptions:
    en: the event of a computer keyboard or key input device key being pressed.
```

## KBDMouse 0.1
```yaml
# clients=indb.Csv
"*": https://github.com/mindey/ooio/wiki/keylogger-event
0:
  "*": _:creation-date#unix_seconds
1:
  "*": https://github.com/mindey/ooio/wiki/keylog-event-type#karrow
2:
  "*": https://github.com/mindey/ooio/wiki/keylog-event-value#keysym_or_keycode
```