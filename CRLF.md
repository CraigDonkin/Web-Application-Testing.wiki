# CRLF

- Carriage Return Line Feed 
- Submit CRL into a request via a HTTP parameter
- Can cause a response splitting attack 
- %0d%0A
- Often break out of the location header
- Inject a cookie
- Write HTML to the page
- Write XSS to the page 



```
http://www.vulnerable.com/%0D%0ASet-Cookie:cookie=value
```

