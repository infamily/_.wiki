```yaml
aliases:
    en: ['topic']
    lt: ['tema']
    cn: ['话题']
descriptions:
    en: part of content that is described by the rest of the content
```

## generic
```yaml
title: {'*': '_:title'}
body: {'*': '_:body'}
comments:
- {'*': '_:comment'}
```

## google-plus
```yaml
'*': '_:topic'
url: {'*': '-'}
body: {'*': '_:body'}
comments:
- {'*': '_:comment'}
date: {'*': '_:date#isoformat|lambda _:_.gplus_date(_, logged)'}
logged: {'*': '_:get-time'}
media:
  '*': '_:media'
  link: {'*': '_:media-url'}
photo_urls: {'*': '_:photo-urls'}
photos:
- {'*': '_:cover-image'}
_reply: {'*': '_:write-comment', '@': ['GooglePlus.reply']}
```