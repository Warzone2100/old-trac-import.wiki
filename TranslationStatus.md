# Current Status of Translations
```
cs.po: 13.0279% done - 327 translated messages, 143 fuzzy translations, 2040 untranslated messages.
da.po: 13.1076% done - 329 translated messages, 399 fuzzy translations, 1782 untranslated messages.
de.po: 100% done - 2510 translated messages.
en_GB.po: 81.5538% done - 2047 translated messages, 359 fuzzy translations, 104 untranslated messages.
es.po: 99.9602% done - 2509 translated messages, 1 untranslated message.
et_EE.po: 99.0837% done - 2487 translated messages, 21 fuzzy translations, 2 untranslated messages.
fi.po: 6.77291% done - 170 translated messages, 29 fuzzy translations, 2311 untranslated messages.
fr.po: 89.243% done - 2240 translated messages, 204 fuzzy translations, 66 untranslated messages.
fy.po: 7.13147% done - 179 translated messages, 51 fuzzy translations, 2280 untranslated messages.
ga.po: 2.70916% done - 68 translated messages, 33 fuzzy translations, 2409 untranslated messages.
hr.po: 27.8088% done - 698 translated messages, 20 fuzzy translations, 1792 untranslated messages.
it.po: 99.8406% done - 2506 translated messages, 3 fuzzy translations, 1 untranslated message.
la.po: 0.199203% done - 5 translated messages, 51 fuzzy translations, 2454 untranslated messages.
lt.po: 2.5498% done - 64 translated messages, 33 fuzzy translations, 2413 untranslated messages.
nb.po: 6.25498% done - 157 translated messages, 92 fuzzy translations, 2261 untranslated messages.
nl.po: 49.0438% done - 1231 translated messages, 237 fuzzy translations, 1042 untranslated messages.
pl.po: 100% done - 2510 translated messages.
pt_BR.po: 98.6454% done - 2476 translated messages, 30 fuzzy translations, 4 untranslated messages.
pt.po: 92.6295% done - 2325 translated messages, 148 fuzzy translations, 37 untranslated messages.
ro.po: 0.677291% done - 17 translated messages, 20 fuzzy translations, 2473 untranslated messages.
ru.po: 98.6853% done - 2477 translated messages, 28 fuzzy translations, 5 untranslated messages.
sl.po: 92.749% done - 2328 translated messages, 140 fuzzy translations, 42 untranslated messages.
uk_UA.po: 98.6056% done - 2475 translated messages, 30 fuzzy translations, 5 untranslated messages.
zh_CN.po: 17.0518% done - 428 translated messages, 182 fuzzy translations, 1900 untranslated messages.
zh_TW.po: 88.8845% done - 2231 translated messages, 201 fuzzy translations, 78 untranslated messages.
```
Statistics for 2.3 as of [10630], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
