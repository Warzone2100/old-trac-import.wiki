# Current Status of Translations
3.1, automatically updated by the buildbot:
[[Include(http://buildbot.wz2100.net/files/translations-statistics-3.1.txt, text/plain)]]
[http://buildbot.wz2100.net/files/translations-statistics-3.1.txt](http://buildbot.wz2100.net/files/translations-statistics-3.1.txt)


Done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i 2>&1; done
```
