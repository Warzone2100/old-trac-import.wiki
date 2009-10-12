# Current Status of Translations
```
cs.po: 13.7945% done - 329 translated messages, 104 fuzzy translations, 1952 untranslated messages.
da.po: 14.0881% done - 336 translated messages, 333 fuzzy translations, 1716 untranslated messages.
de.po: 99.1614% done - 2365 translated messages, 14 fuzzy translations, 6 untranslated messages.
en_GB.po: 86.3312% done - 2059 translated messages, 253 fuzzy translations, 73 untranslated messages.
es.po: 86.457% done - 2062 translated messages, 253 fuzzy translations, 70 untranslated messages.
et_EE.po: 99.2034% done - 2366 translated messages, 13 fuzzy translations, 6 untranslated messages.
fi.po: 3.85744% done - 92 translated messages, 28 fuzzy translations, 2265 untranslated messages.
fr.po: 92.7463% done - 2212 translated messages, 97 fuzzy translations, 76 untranslated messages.
fy.po: 7.71488% done - 184 translated messages, 32 fuzzy translations, 2169 untranslated messages.
ga.po: 2.97694% done - 71 translated messages, 18 fuzzy translations, 2296 untranslated messages.
it.po: 98.1551% done - 2341 translated messages, 33 fuzzy translations, 11 untranslated messages.
la.po: 0.209644% done - 5 translated messages, 36 fuzzy translations, 2344 untranslated messages.
lt.po: 2.68344% done - 64 translated messages, 23 fuzzy translations, 2298 untranslated messages.
nb.po: 6.75052% done - 161 translated messages, 69 fuzzy translations, 2155 untranslated messages.
nl.po: 45.4927% done - 1085 translated messages, 154 fuzzy translations, 1146 untranslated messages.
pl.po: 88.218% done - 2104 translated messages, 235 fuzzy translations, 46 untranslated messages.
pt_BR.po: 95.9329% done - 2288 translated messages, 68 fuzzy translations, 29 untranslated messages.
pt.po: 97.8616% done - 2334 translated messages, 44 fuzzy translations, 7 untranslated messages.
ro.po: 0.712788% done - 17 translated messages, 14 fuzzy translations, 2354 untranslated messages.
ru.po: 98.9099% done - 2359 translated messages, 20 fuzzy translations, 6 untranslated messages.
sl.po: 98.1551% done - 2341 translated messages, 33 fuzzy translations, 11 untranslated messages.
zh_CN.po: 18.1971% done - 434 translated messages, 120 fuzzy translations, 1831 untranslated messages.
zh_TW.po: 93.9203% done - 2240 translated messages, 96 fuzzy translations, 49 untranslated messages.
```
Statistics for 2.2 as of [8287], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
