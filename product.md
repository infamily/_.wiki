```yaml
aliases:
  en: ['product']
  cn: ['产品']
  lt: ['produktas']
definitions:
  en: items produced
```

## schema.org
Specifically, the from https://schema.org/Product
```yaml
- '*': ''
  properties:
    image: {'*': ''}
    name: {'*': ''}
    offers:
      properties:
        availability: {'*': ''}
        price: {'*': ''}
        priceCurrency: {'*': ''}
      type: {'*': ''}
  type: {'*': ''}
```