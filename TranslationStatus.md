# Current Status of Translations
```
cs.po: 13.1961% done - 327 translated messages, 133 fuzzy translations, 2018 untranslated messages.
da.po: 13.2768% done - 329 translated messages, 373 fuzzy translations, 1776 untranslated messages.
de.po: 100% done - 2478 translated messages.
en_GB.po: 82.6069% done - 2047 translated messages, 330 fuzzy translations, 101 untranslated messages.
es.po: 100% done - 2478 translated messages.
et_EE.po: 99.9596% done - 2477 translated messages, 1 untranslated message.
fi.po: 6.86037% done - 170 translated messages, 29 fuzzy translations, 2279 untranslated messages.
fr.po: 90.2744% done - 2237 translated messages, 178 fuzzy translations, 63 untranslated messages.
fy.po: 7.22357% done - 179 translated messages, 50 fuzzy translations, 2249 untranslated messages.
ga.po: 2.74415% done - 68 translated messages, 33 fuzzy translations, 2377 untranslated messages.
hr.po: 18.0791% done - 448 translated messages, 3 fuzzy translations, 2027 untranslated messages.
it.po: 95.2785% done - 2361 translated messages, 83 fuzzy translations, 34 untranslated messages.
la.po: 0.201776% done - 5 translated messages, 42 fuzzy translations, 2431 untranslated messages.
lt.po: 2.58273% done - 64 translated messages, 32 fuzzy translations, 2382 untranslated messages.
nb.po: 6.33575% done - 157 translated messages, 92 fuzzy translations, 2229 untranslated messages.
nl.po: 49.6772% done - 1231 translated messages, 209 fuzzy translations, 1038 untranslated messages.
pl.po: 99.8386% done - 2474 translated messages, 3 fuzzy translations, 1 untranslated message.
pt_BR.po: 100% done - 2478 translated messages.
pt.po: 93.7046% done - 2322 translated messages, 122 fuzzy translations, 34 untranslated messages.
ro.po: 0.686037% done - 17 translated messages, 20 fuzzy translations, 2441 untranslated messages.
ru.po: 99.9193% done - 2476 translated messages, 1 fuzzy translation, 1 untranslated message.
sl.po: 93.8257% done - 2325 translated messages, 114 fuzzy translations, 39 untranslated messages.
uk_UA.po: 99.9596% done - 2477 translated messages, 1 untranslated message.
zh_CN.po: 17.272% done - 428 translated messages, 156 fuzzy translations, 1894 untranslated messages.
zh_TW.po: 89.9112% done - 2228 translated messages, 175 fuzzy translations, 75 untranslated messages.
```
Statistics for 2.3 as of [9831], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
