How-to
=====


## Read Nginx logs

Use cases

- Check for scrapping
- DDOs
- etc


``` sh
#!/bin/bash

ssh bastion -t ssh prod-web-1 "tail -f -n0 /mnt/logs/nginx/app1.access.log" \
  | sed 's/?[^ ]*//g' `: Remove query parameters from url`  \
  | sed  '/^127\.0\.0\.1/d' `: Remove akamai localhost requests` \
  | sed  '/^66\.249\.67\./d' `: Remove googlebot requests` \
  | sed  '/^5\.255\.253\./d' `: Remove yandex bot requests` \
  | logstalgia --sync  --800x600 \
   -g akamai,^/akamai/,5 \
#   -g appointment,^/health/appointment/book,5 \
#   -g api,^/health/api/,15 \
#   -g core-api,^/health/core-api/,15 \
#   -g vn,^/health/vn/,10 \
#   -g appointment,^/health/appointment/,30 \
#   -g doctors,^/doctors/,30 \
#   -g images,^/images/,10 \
#   -g js,^/js/,20

```

more...

``` sh
#!/bin/bash

ssh bastion -t ssh prod-web-1 "tail -f -n0 /mnt/logs/nginx/fabric.access.log" \
  | sed 's/?[^ ]*//g' `: Remove query parameters from url`  \
  | sed  '/^127\.0\.0\.1/d' `: Remove akamai localhost requests` \
  | sed  '/^66\.249\.67\./d' `: Remove googlebot requests` \
  | sed  '/^5\.255\.253\./d' `: Remove yandex bot requests` \
  | logstalgia --sync  --800x600 \
   -g akamai,^/akamai/,5 \
   -g appointment,^/health/appointment/book,5 \
   -g api,^/health/api/,15 \
   -g core-api,^/health/core-api/,15 \
   -g vn,^/health/vn/,10 \
#   -g appointment,^/health/appointment/,30 \
#   -g doctors,^/doctors/,30 \
#   -g images,^/images/,10 \
#   -g js,^/js/,20
```