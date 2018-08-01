```yaml
aliases:
    en: 
        - topic
    lt:
        - tema
    cn:
        - 话题
descriptions:
    en: part of content that is described by the rest of the content
```

## google-plus-subtools-01
```yaml
# clients=PyPI:subtools.selenium.google.GooglePlus
'*': '_:topic'
url: {'*': '_:source'}
body: {'*': '_:body'}
comments:
- {'*': '_:comment'}
date: {'*': '_:date#isoformat|lambda _:_.gplus_date(_, logged)'}
logged: {'*': '_:get-time'}
media:
  link: {'*': '_:media-url'}
photos:
- {'*': '_:cover-image'}
```