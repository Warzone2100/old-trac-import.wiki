# Current Status of Translations
```
cs.po: 13.6023% done - 327 translated messages, 113 fuzzy translations, 1964 untranslated messages.
da.po: 13.7687% done - 331 translated messages, 348 fuzzy translations, 1725 untranslated messages.
de.po: 100% done - 2404 translated messages.
en_GB.po: 85.3993% done - 2053 translated messages, 269 fuzzy translations, 82 untranslated messages.
es.po: 85.5241% done - 2056 translated messages, 269 fuzzy translations, 79 untranslated messages.
et_EE.po: 99.8336% done - 2400 translated messages, 4 fuzzy translations.
fi.po: 7.07155% done - 170 translated messages, 19 fuzzy translations, 2215 untranslated messages.
fr.po: 93.386% done - 2245 translated messages, 119 fuzzy translations, 40 untranslated messages.
fy.po: 7.52912% done - 181 translated messages, 42 fuzzy translations, 2181 untranslated messages.
ga.po: 2.82862% done - 68 translated messages, 27 fuzzy translations, 2309 untranslated messages.
it.po: 98.5857% done - 2370 translated messages, 23 fuzzy translations, 11 untranslated messages.
la.po: 0.207987% done - 5 translated messages, 36 fuzzy translations, 2363 untranslated messages.
lt.po: 2.66223% done - 64 translated messages, 26 fuzzy translations, 2314 untranslated messages.
nb.po: 6.53078% done - 157 translated messages, 79 fuzzy translations, 2168 untranslated messages.
nl.po: 51.4559% done - 1237 translated messages, 166 fuzzy translations, 1001 untranslated messages.
pl.po: 99.4592% done - 2391 translated messages, 4 fuzzy translations, 9 untranslated messages.
pt_BR.po: 98.7521% done - 2374 translated messages, 20 fuzzy translations, 10 untranslated messages.
pt.po: 96.8802% done - 2329 translated messages, 62 fuzzy translations, 13 untranslated messages.
ro.po: 0.707155% done - 17 translated messages, 16 fuzzy translations, 2371 untranslated messages.
ru.po: 98.5857% done - 2370 translated messages, 23 fuzzy translations, 11 untranslated messages.
sl.po: 97.005% done - 2332 translated messages, 54 fuzzy translations, 18 untranslated messages.
zh_CN.po: 17.8037% done - 428 translated messages, 134 fuzzy translations, 1842 untranslated messages.
zh_TW.po: 92.9285% done - 2234 translated messages, 113 fuzzy translations, 57 untranslated messages.
```
Statistics for 2.3 as of [9003], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
