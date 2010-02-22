# Current Status of Translations
```
cs.po: 13.159% done - 327 translated messages, 134 fuzzy translations, 2024 untranslated messages.
da.po: 13.2394% done - 329 translated messages, 378 fuzzy translations, 1778 untranslated messages.
de.po: 100% done - 2485 translated messages.
en_GB.po: 82.3742% done - 2047 translated messages, 335 fuzzy translations, 103 untranslated messages.
es.po: 99.7988% done - 2480 translated messages, 3 fuzzy translations, 2 untranslated messages.
et_EE.po: 99.7988% done - 2480 translated messages, 2 fuzzy translations, 3 untranslated messages.
fi.po: 6.84105% done - 170 translated messages, 29 fuzzy translations, 2286 untranslated messages.
fr.po: 90.1408% done - 2240 translated messages, 180 fuzzy translations, 65 untranslated messages.
fy.po: 7.20322% done - 179 translated messages, 50 fuzzy translations, 2256 untranslated messages.
ga.po: 2.73642% done - 68 translated messages, 33 fuzzy translations, 2384 untranslated messages.
hr.po: 23.5815% done - 586 translated messages, 8 fuzzy translations, 1891 untranslated messages.
it.po: 95.1308% done - 2364 translated messages, 85 fuzzy translations, 36 untranslated messages.
la.po: 0.201207% done - 5 translated messages, 43 fuzzy translations, 2437 untranslated messages.
lt.po: 2.57545% done - 64 translated messages, 32 fuzzy translations, 2389 untranslated messages.
nb.po: 6.31791% done - 157 translated messages, 92 fuzzy translations, 2236 untranslated messages.
nl.po: 49.5372% done - 1231 translated messages, 214 fuzzy translations, 1040 untranslated messages.
pl.po: 100% done - 2485 translated messages.
pt_BR.po: 99.7183% done - 2478 translated messages, 5 fuzzy translations, 2 untranslated messages.
pt.po: 93.5614% done - 2325 translated messages, 124 fuzzy translations, 36 untranslated messages.
ro.po: 0.684105% done - 17 translated messages, 20 fuzzy translations, 2448 untranslated messages.
ru.po: 99.7586% done - 2479 translated messages, 3 fuzzy translations, 3 untranslated messages.
sl.po: 93.6821% done - 2328 translated messages, 116 fuzzy translations, 41 untranslated messages.
uk_UA.po: 99.6781% done - 2477 translated messages, 5 fuzzy translations, 3 untranslated messages.
zh_CN.po: 17.2233% done - 428 translated messages, 161 fuzzy translations, 1896 untranslated messages.
zh_TW.po: 89.7787% done - 2231 translated messages, 177 fuzzy translations, 77 untranslated messages.
```
Statistics for 2.3 as of [9941], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
