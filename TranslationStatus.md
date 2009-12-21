# Current Status of Translations
```
cs.po: 13.625% done - 327 translated messages, 112 fuzzy translations, 1961 untranslated messages.
da.po: 13.7917% done - 331 translated messages, 346 fuzzy translations, 1723 untranslated messages.
de.po: 100% done - 2400 translated messages.
en_GB.po: 85.5417% done - 2053 translated messages, 266 fuzzy translations, 81 untranslated messages.
es.po: 85.6667% done - 2056 translated messages, 266 fuzzy translations, 78 untranslated messages.
et_EE.po: 99% done - 2376 translated messages, 16 fuzzy translations, 8 untranslated messages.
fi.po: 3.79167% done - 91 translated messages, 35 fuzzy translations, 2274 untranslated messages.
fr.po: 93.8333% done - 2252 translated messages, 110 fuzzy translations, 38 untranslated messages.
fy.po: 7.54167% done - 181 translated messages, 41 fuzzy translations, 2178 untranslated messages.
ga.po: 2.83333% done - 68 translated messages, 26 fuzzy translations, 2306 untranslated messages.
it.po: 99% done - 2376 translated messages, 15 fuzzy translations, 9 untranslated messages.
la.po: 0.208333% done - 5 translated messages, 36 fuzzy translations, 2359 untranslated messages.
lt.po: 2.66667% done - 64 translated messages, 25 fuzzy translations, 2311 untranslated messages.
nb.po: 6.54167% done - 157 translated messages, 77 fuzzy translations, 2166 untranslated messages.
nl.po: 51.7917% done - 1243 translated messages, 158 fuzzy translations, 999 untranslated messages.
pl.po: 87.4167% done - 2098 translated messages, 248 fuzzy translations, 54 untranslated messages.
pt_BR.po: 99.1667% done - 2380 translated messages, 12 fuzzy translations, 8 untranslated messages.
pt.po: 97.1667% done - 2332 translated messages, 54 fuzzy translations, 14 untranslated messages.
ro.po: 0.708333% done - 17 translated messages, 15 fuzzy translations, 2368 untranslated messages.
ru.po: 99.0417% done - 2377 translated messages, 15 fuzzy translations, 8 untranslated messages.
sl.po: 97.2917% done - 2335 translated messages, 46 fuzzy translations, 19 untranslated messages.
zh_CN.po: 17.8333% done - 428 translated messages, 130 fuzzy translations, 1842 untranslated messages.
zh_TW.po: 93.0833% done - 2234 translated messages, 109 fuzzy translations, 57 untranslated messages.
```
Statistics for 2.3 as of [8761], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
