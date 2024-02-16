https://github.com/xnl-h4ck3r/xnLinkFinder

### Scanning Burp:


* Target > Site Map > Right click on domain > Save selected items
* Check the Base64-encode requests and responses
* Save as targetname.xml

```
python3 xnLinkFinder.py -i target.xml -sf target.*
```

### Scanning a url:

```
python3 xnLinkFinder.py -i example.com -sf example.*
```

### Scanning a JS file:

* Save the file to computer

```
python3 xnLinkFinder.py -i file.js -sf target.*
```

