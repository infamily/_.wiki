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
## infinity-topic-01
```yaml
```

## google-plus-01
```yaml
# clients=PyPI:subtools.selenium.google.GooglePlus
*: _:topic
url: {'*': '_:.'}
date: {'*': '_:date#isoformat|lambda _:_.gplus_date(_, logged)'}
body: {'*': '.:body'}
comments: [{'*': '_:comment'}]
photos: [{'*': '_:cover-photo'}]
logged: {'*': '_:get-time'}
media: {'link': {'*': '_:media-url'}}
```