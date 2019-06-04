# Cross Site Redirection - Window.opener

- Where you have 

```
blah.com/postlogin?redirect=home
blah.com/postlogin?redirect=https://google.com
blah.com/postlogin?redirect=javascript:alert(1)

```

- The XSS you are limited by same origin policy
- So you couldn't get someone cookies or steal some data etc 
- However can use the window.opener object
  - This gives partial access to the linking page
  - <https://developer.mozilla.org/en-US/docs/Web/API/Window/opener>



```
blah.com/postlogin?redirect=javascvript:window.opener.location='javascript:alert(1)'
```

- The developers should use rel=noopener which would limit this to just a cross site redirect attack 