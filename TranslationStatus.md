# Current Status of Translations
```
cs.po: 12.0309% done - 327 translated messages, 145 fuzzy translations, 2246 untranslated messages.
da.po: 12.1045% done - 329 translated messages, 402 fuzzy translations, 1987 untranslated messages.
de.po: 100% done - 2718 translated messages.
en_GB.po: 75.3863% done - 2049 translated messages, 392 fuzzy translations, 277 untranslated messages.
es.po: 92.3841% done - 2511 translated messages, 33 fuzzy translations, 174 untranslated messages.
et_EE.po: 91.5747% done - 2489 translated messages, 55 fuzzy translations, 174 untranslated messages.
fi.po: 6.2546% done - 170 translated messages, 29 fuzzy translations, 2519 untranslated messages.
fr.po: 85.504% done - 2324 translated messages, 115 fuzzy translations, 279 untranslated messages.
fy.po: 6.58572% done - 179 translated messages, 51 fuzzy translations, 2488 untranslated messages.
ga.po: 2.50184% done - 68 translated messages, 33 fuzzy translations, 2617 untranslated messages.
hr.po: 25.6806% done - 698 translated messages, 25 fuzzy translations, 1995 untranslated messages.
it.po: 92.3841% done - 2511 translated messages, 35 fuzzy translations, 172 untranslated messages.
la.po: 0.183959% done - 5 translated messages, 51 fuzzy translations, 2662 untranslated messages.
lt.po: 2.35467% done - 64 translated messages, 33 fuzzy translations, 2621 untranslated messages.
nb.po: 5.77631% done - 157 translated messages, 92 fuzzy translations, 2469 untranslated messages.
nl.po: 45.2907% done - 1231 translated messages, 250 fuzzy translations, 1237 untranslated messages.
pl.po: 92.3473% done - 2510 translated messages, 26 fuzzy translations, 182 untranslated messages.
pt_BR.po: 92.2737% done - 2508 translated messages, 28 fuzzy translations, 182 untranslated messages.
pt.po: 85.6144% done - 2327 translated messages, 182 fuzzy translations, 209 untranslated messages.
ro.po: 0.62546% done - 17 translated messages, 20 fuzzy translations, 2681 untranslated messages.
ru.po: 91.1332% done - 2477 translated messages, 58 fuzzy translations, 183 untranslated messages.
sl.po: 85.7248% done - 2330 translated messages, 174 fuzzy translations, 214 untranslated messages.
uk_UA.po: 92.3473% done - 2510 translated messages, 26 fuzzy translations, 182 untranslated messages.
zh_CN.po: 15.7469% done - 428 translated messages, 186 fuzzy translations, 2104 untranslated messages.
zh_TW.po: 82.1192% done - 2232 translated messages, 234 fuzzy translations, 252 untranslated messages.
```
Statistics for 2.3 as of [10738], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
