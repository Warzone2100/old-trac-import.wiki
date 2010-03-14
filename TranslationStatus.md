# Current Status of Translations
```
cs.po: 13.1378% done - 327 translated messages, 138 fuzzy translations, 2024 untranslated messages.
da.po: 13.2182% done - 329 translated messages, 381 fuzzy translations, 1779 untranslated messages.
de.po: 99.9598% done - 2488 translated messages, 1 fuzzy translation.
en_GB.po: 82.2419% done - 2047 translated messages, 339 fuzzy translations, 103 untranslated messages.
es.po: 99.6384% done - 2480 translated messages, 7 fuzzy translations, 2 untranslated messages.
et_EE.po: 99.6384% done - 2480 translated messages, 6 fuzzy translations, 3 untranslated messages.
fi.po: 6.83005% done - 170 translated messages, 29 fuzzy translations, 2290 untranslated messages.
fr.po: 89.996% done - 2240 translated messages, 184 fuzzy translations, 65 untranslated messages.
fy.po: 7.19164% done - 179 translated messages, 51 fuzzy translations, 2259 untranslated messages.
ga.po: 2.73202% done - 68 translated messages, 33 fuzzy translations, 2388 untranslated messages.
hr.po: 23.5436% done - 586 translated messages, 8 fuzzy translations, 1895 untranslated messages.
it.po: 99.9598% done - 2488 translated messages, 1 fuzzy translation.
la.po: 0.200884% done - 5 translated messages, 46 fuzzy translations, 2438 untranslated messages.
lt.po: 2.57131% done - 64 translated messages, 33 fuzzy translations, 2392 untranslated messages.
nb.po: 6.30775% done - 157 translated messages, 92 fuzzy translations, 2240 untranslated messages.
nl.po: 49.4576% done - 1231 translated messages, 218 fuzzy translations, 1040 untranslated messages.
pl.po: 99.9598% done - 2488 translated messages, 1 fuzzy translation.
pt_BR.po: 99.5581% done - 2478 translated messages, 9 fuzzy translations, 2 untranslated messages.
pt.po: 93.411% done - 2325 translated messages, 128 fuzzy translations, 36 untranslated messages.
ro.po: 0.683005% done - 17 translated messages, 20 fuzzy translations, 2452 untranslated messages.
ru.po: 99.5982% done - 2479 translated messages, 7 fuzzy translations, 3 untranslated messages.
sl.po: 93.5315% done - 2328 translated messages, 120 fuzzy translations, 41 untranslated messages.
uk_UA.po: 99.5179% done - 2477 translated messages, 9 fuzzy translations, 3 untranslated messages.
zh_CN.po: 17.1957% done - 428 translated messages, 164 fuzzy translations, 1897 untranslated messages.
zh_TW.po: 89.6344% done - 2231 translated messages, 181 fuzzy translations, 77 untranslated messages.
```
Statistics for 2.3 as of [10271], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
