```yaml
aliases:
  en: ['inf server']
  lt: ['inf serveris']
  cn: ['inf 服务器']
  ru: ['inf сервер']
  ja: ['inf サーバ']
  de: ['inf server']
```

## api-version-1
```yaml
```

## backends-version-1

### transactions.hourpricesnapshot
```yaml
'*': ''
fields:
  base:
    '*': ''
  blockchain:
    '*': ''
  blockchain_tx:
    '*': ''
  created_date:
    '*': ''
  data:
    count:
      '*': ''
    file_type:
      '*': ''
    limit:
      '*': ''
    observation_end:
      '*': ''
    observation_start:
      '*': ''
    observations:
    - '*': ''
      date:
        '*': ''
      realtime_end:
        '*': ''
      realtime_start:
        '*': ''
      value:
        '*': ''
    offset:
      '*': ''
    order_by:
      '*': ''
    output_type:
      '*': ''
    realtime_end:
      '*': ''
    realtime_start:
      '*': ''
    sort_order:
      '*': ''
    units:
      '*': ''
  endpoint:
    '*': ''
  name:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### database.constance
```yaml
'*': ''
fields:
  key:
    '*': ''
  value:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### auth.permission
```yaml
'*': ''
fields:
  codename:
    '*': ''
  content_type:
    '*': ''
  name:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### trade.payment
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  owner:
    '*': ''
  paid:
    '*': ''
  platform:
    '*': ''
  provider:
    '*': ''
  request:
    amount:
      '*': ''
    card:
      cvc:
        '*': ''
      exp_month:
        '*': ''
      exp_year:
        '*': ''
      number:
        '*': ''
    currency:
      '*': ''
    description:
      '*': ''
  response:
    '*': ''
  topic:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.currency
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  enabled:
    '*': ''
  label:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### admin.logentry
```yaml
'*': ''
fields:
  action_flag:
    '*': ''
  action_time:
    '*': ''
  change_message:
    '*': ''
  content_type:
    '*': ''
  object_id:
    '*': ''
  object_repr:
    '*': ''
  user:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### auth.group
```yaml
'*': ''
fields:
  name:
    '*': ''
  permissions:
  - '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.currencypricesnapshot
```yaml
'*': ''
fields:
  base:
    '*': ''
  blockchain:
    '*': ''
  blockchain_tx:
    '*': ''
  created_date:
    '*': ''
  data:
    base:
      '*': ''
    date:
      '*': ''
    rates:
      AUD:
        '*': ''
      BGN:
        '*': ''
      BRL:
        '*': ''
      CAD:
        '*': ''
      CHF:
        '*': ''
      CNY:
        '*': ''
      CZK:
        '*': ''
      DKK:
        '*': ''
      GBP:
        '*': ''
      HKD:
        '*': ''
      HRK:
        '*': ''
      HUF:
        '*': ''
      IDR:
        '*': ''
      ILS:
        '*': ''
      INR:
        '*': ''
      JPY:
        '*': ''
      KRW:
        '*': ''
      MXN:
        '*': ''
      MYR:
        '*': ''
      NOK:
        '*': ''
      NZD:
        '*': ''
      PHP:
        '*': ''
      PLN:
        '*': ''
      RON:
        '*': ''
      RUB:
        '*': ''
      SEK:
        '*': ''
      SGD:
        '*': ''
      THB:
        '*': ''
      TRY:
        '*': ''
      USD:
        '*': ''
      ZAR:
        '*': ''
  endpoint:
    '*': ''
  name:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### core.comment
```yaml
'*': ''
fields:
  assumed_hours:
    '*': ''
  blockchain:
    '*': ''
  claimed_hours:
    '*': ''
  created_date:
    '*': ''
  data: {}
  languages:
    '*': ''
  owner:
    '*': ''
  parent:
    '*': ''
  source:
    '*': ''
  text:
    '*': ''
  topic:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### contenttypes.contenttype
```yaml
'*': ''
fields:
  app_label:
    '*': ''
  model:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### core.topic
```yaml
'*': ''
fields:
  blockchain:
    '*': ''
  body:
    '*': ''
  categories:
  - '*': ''
  comment_count:
    '*': ''
  created_date:
    '*': ''
  data: {}
  editors:
  - '*': ''
  is_draft:
    '*': ''
  languages:
    '*': ''
  owner:
    '*': ''
  parents:
  - '*': ''
  source:
    '*': ''
  title:
    '*': ''
  type:
    '*': ''
  unsubscribed:
  - '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.commentsnapshot
```yaml
'*': ''
fields:
  blockchain:
    '*': ''
  blockchain_tx:
    '*': ''
  comment:
    '*': ''
  created_date:
    '*': ''
  data:
    fields:
      assumed_hours:
        '*': ''
      blockchain:
        '*': ''
      claimed_hours:
        '*': ''
      created_date:
        '*': ''
      data: {}
      languages:
        '*': ''
      owner:
        '*': ''
      parent:
        '*': ''
      source:
        '*': ''
      text:
        '*': ''
      topic:
        '*': ''
      updated_date:
        '*': ''
    model:
      '*': ''
    pk:
      '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### sessions.session
```yaml
'*': ''
fields:
  expire_date:
    '*': ''
  session_data:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### users.languagename
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  enabled:
    '*': ''
  lang:
    '*': ''
  name:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### account.emailaddress
```yaml
'*': ''
fields:
  email:
    '*': ''
  primary:
    '*': ''
  user:
    '*': ''
  verified:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.transaction
```yaml
'*': ''
fields:
  comment:
    '*': ''
  created_date:
    '*': ''
  currency_price:
    '*': ''
  donated_hours:
    '*': ''
  hour_price:
    '*': ''
  hour_unit_cost:
    '*': ''
  matched_hours:
    '*': ''
  payment_amount:
    '*': ''
  payment_currency:
    '*': ''
  payment_recipient:
    '*': ''
  payment_sender:
    '*': ''
  snapshot:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### captcha.captchastore
```yaml
'*': ''
fields:
  challenge:
    '*': ''
  expiration:
    '*': ''
  hashkey:
    '*': ''
  response:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### meta.instance
```yaml
'*': ''
fields:
  concept:
    '*': ''
  created_date:
    '*': ''
  data: {}
  description:
    '*': ''
  identifiers:
    '*': ''
  info:
    '*': ''
  languages:
    '*': ''
  owner:
    '*': ''
  role:
    '*': ''
  schema:
    '*': ''
  source:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### users.cryptokeypair
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  private_key:
    '*': ''
  public_key:
    '*': ''
  type:
    '*': ''
  updated_date:
    '*': ''
  user:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### users.memberorganization
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  domains:
    '*': ''
  identifiers:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### meta.schema
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  name:
    '*': ''
  owner:
    '*': ''
  specification:
  - ? ''
    : - '*': ''
    '*': ''
    "\u52A8\u6001":
    - '*': ''
      href:
        ? ''
        : - '*': ''
      target:
        ? ''
        : - '*': ''
      title:
        ? ''
        : - '*': ''
    "\u5730\u5740":
      "\u4F20\u771F":
        ? ''
        : - '*': ''
      "\u4FE1\u7528\u4EE3\u7801":
        ? ''
        : - '*': ''
      "\u539F\u59CB\u57FA\u91D1":
        ? ''
        : - '*': ''
      "\u5730\u5740":
        ? ''
        : - '*': ''
      "\u5B97\u65E8":
        ? ''
        : - '*': ''
      "\u6210\u7ACB\u65F6\u95F4":
        ? ''
        : - '*': ''
      "\u7406\u4E8B\u957F":
        ? ''
        : - '*': ''
      "\u7535\u8BDD":
        ? ''
        : - '*': ''
      "\u767B\u8BB0\u90E8\u95E8":
        ? ''
        : - '*': ''
      "\u79D8\u4E66\u957F":
        ? ''
        : - '*': ''
      "\u7C7B\u578B":
        ? ''
        : - '*': ''
      "\u7F51\u5740":
        ? ''
        : - '*': ''
      "\u90AE\u7BB1":
        ? ''
        : - '*': ''
    "\u57FA\u91D1":
      href:
        ? ''
        : - '*': ''
      target:
        ? ''
        : - '*': ''
      title:
        ? ''
        : - '*': ''
    "\u6392\u540D":
      "\u516C\u76CA\u652F\u51FA":
        "\u5168\u56FD\u6392\u540D":
          ? ''
          : - '*': ''
        "\u516C\u52DF\u6392\u540D":
          ? ''
          : - '*': ''
      "\u51C0\u8D44\u4EA7":
        "\u5168\u56FD\u6392\u540D":
          ? ''
          : - '*': ''
        "\u516C\u52DF\u6392\u540D":
          ? ''
          : - '*': ''
      "\u6350\u8D60\u6536\u5165":
        "\u5168\u56FD\u6392\u540D":
          ? ''
          : - '*': ''
        "\u516C\u52DF\u6392\u540D":
          ? ''
          : - '*': ''
    "\u6982\u8981":
      "\u51C0\u8D44\u4EA7":
        ? ''
        : - '*': ''
      "\u52A0\u5165\u5BF9\u6BD4":
        ? ''
        : - '*': ''
      "\u52DF\u6350\u65B9\u5F0F":
        ? ''
        : - '*': ''
      "\u57FA\u91D1\u4F1A\u540D\u79F0":
        ? ''
        : - '*': ''
      "\u5B98\u65B9\u7F51\u7AD9":
        ? ''
        : - '*': ''
      "\u6240\u5728\u5730":
        ? ''
        : - '*': ''
      "\u7C7B\u578B":
        ? ''
        : - '*': ''
      "\u7F51\u5740":
        ? ''
        : - '*': ''
      "\u900F\u660E\u5EA6":
        ? ''
        : - '*': ''
    "\u7AE0\u7A0B":
    - '*': ''
      href:
        ? ''
        : - '*': ''
      title:
        ? ''
        : - '*': ''
    "\u8D22\u52A1":
      "\u5355\u4F4D":
        ? ''
        : - '*': ''
      "\u8868\u683C":
        "\u51C0\u8D44\u4EA7":
          "2014\u5E74":
            ? ''
            : - '*': ''
          "2015\u5E74":
            ? ''
            : - '*': ''
        "\u6350\u8D60\u6536\u5165":
          "2014\u5E74":
            ? ''
            : - '*': ''
          "2015\u5E74":
            ? ''
            : - '*': ''
    "\u9879\u76EE":
      "\u5173\u6CE8\u9886\u57DF":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
      "\u5E74\u5EA6\u652F\u51FA":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
      "\u5E74\u5EA6\u6536\u5165":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
      "\u6267\u884C\u5E74\u5EA6":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
      "\u9879\u76EE\u540D\u79F0":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
      "\u9879\u76EE\u7B80\u4ECB":
        '1':
          ? ''
          : - '*': ''
        '2':
          ? ''
          : - '*': ''
        '3':
          ? ''
          : - '*': ''
        '4':
          ? ''
          : - '*': ''
        '5':
          ? ''
          : - '*': ''
  types:
  - '*': ''
  updated_date:
    '*': ''
  version:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### authtoken.token
```yaml
'*': ''
fields:
  created:
    '*': ''
  user:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### meta.type
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  data: {}
  definition:
    '*': ''
  is_category:
    '*': ''
  languages:
    '*': ''
  name:
    '*': ''
  parents:
  - '*': ''
  source:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.contributioncertificate
```yaml
'*': ''
fields:
  broken:
    '*': ''
  comment_snapshot:
    '*': ''
  created_date:
    '*': ''
  hours:
    '*': ''
  interaction:
    '*': ''
  matched:
    '*': ''
  parent:
    '*': ''
  received_by:
    '*': ''
  transaction:
    '*': ''
  type:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### transactions.interaction
```yaml
'*': ''
fields:
  claimed_hours_to_match:
    '*': ''
  comment:
    '*': ''
  created_date:
    '*': ''
  snapshot:
    '*': ''
  updated_date:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### users.onetimepassword
```yaml
'*': ''
fields:
  created_date:
    '*': ''
  is_active:
    '*': ''
  is_used:
    '*': ''
  login_attempts:
    '*': ''
  one_time_password:
    '*': ''
  updated_date:
    '*': ''
  user:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### users.user
```yaml
'*': ''
fields:
  about:
    '*': ''
  created_date:
    '*': ''
  date_joined:
    '*': ''
  email:
    '*': ''
  first_name:
    '*': ''
  groups:
  - '*': ''
  is_active:
    '*': ''
  is_staff:
    '*': ''
  is_superuser:
    '*': ''
  last_login:
    '*': ''
  last_name:
    '*': ''
  name:
    '*': ''
  password:
    '*': ''
  updated_date:
    '*': ''
  user_permissions:
  - '*': ''
  username:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### sites.site
```yaml
'*': ''
fields:
  domain:
    '*': ''
  name:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```

### trade.reserve
```yaml
'*': ''
fields:
  amount:
    '*': ''
  created_date:
    '*': ''
  currency:
    '*': ''
  currency_price:
    '*': ''
  hour_price:
    '*': ''
  hours:
    '*': ''
  is_test:
    '*': ''
  payment:
    '*': ''
  topic:
    '*': ''
  transaction:
    '*': ''
  updated_date:
    '*': ''
  user:
    '*': ''
model:
  '*': ''
pk:
  '*': ''
```