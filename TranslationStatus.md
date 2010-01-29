# Current Status of Translations
```
cs.po: 13.2015% done - 327 translated messages, 133 fuzzy translations, 2017 untranslated messages.
da.po: 13.2822% done - 329 translated messages, 373 fuzzy translations, 1775 untranslated messages.
de.po: 97.0529% done - 2404 translated messages, 56 fuzzy translations, 17 untranslated messages.
en_GB.po: 82.6403% done - 2047 translated messages, 330 fuzzy translations, 100 untranslated messages.
es.po: 99.9193% done - 2475 translated messages, 1 fuzzy translation, 1 untranslated message.
et_EE.po: 99.9193% done - 2475 translated messages, 1 fuzzy translation, 1 untranslated message.
fi.po: 6.86314% done - 170 translated messages, 29 fuzzy translations, 2278 untranslated messages.
fr.po: 90.2705% done - 2236 translated messages, 178 fuzzy translations, 63 untranslated messages.
fy.po: 7.22648% done - 179 translated messages, 50 fuzzy translations, 2248 untranslated messages.
ga.po: 2.74526% done - 68 translated messages, 33 fuzzy translations, 2376 untranslated messages.
hr.po: 12.3537% done - 306 translated messages, 3 fuzzy translations, 2168 untranslated messages.
it.po: 95.2765% done - 2360 translated messages, 83 fuzzy translations, 34 untranslated messages.
la.po: 0.201857% done - 5 translated messages, 42 fuzzy translations, 2430 untranslated messages.
lt.po: 2.58377% done - 64 translated messages, 32 fuzzy translations, 2381 untranslated messages.
nb.po: 6.33831% done - 157 translated messages, 92 fuzzy translations, 2228 untranslated messages.
nl.po: 49.6972% done - 1231 translated messages, 209 fuzzy translations, 1037 untranslated messages.
pl.po: 99.8385% done - 2473 translated messages, 3 fuzzy translations, 1 untranslated message.
pt_BR.po: 95.438% done - 2364 translated messages, 80 fuzzy translations, 33 untranslated messages.
pt.po: 93.7424% done - 2322 translated messages, 122 fuzzy translations, 33 untranslated messages.
ro.po: 0.686314% done - 17 translated messages, 20 fuzzy translations, 2440 untranslated messages.
ru.po: 99.9193% done - 2475 translated messages, 1 fuzzy translation, 1 untranslated message.
sl.po: 93.8635% done - 2325 translated messages, 114 fuzzy translations, 38 untranslated messages.
uk_UA.po: 19.3783% done - 480 translated messages, 55 fuzzy translations, 1942 untranslated messages.
zh_CN.po: 17.279% done - 428 translated messages, 156 fuzzy translations, 1893 untranslated messages.
zh_TW.po: 89.9475% done - 2228 translated messages, 175 fuzzy translations, 74 untranslated messages.
```
Statistics for 2.3 as of [9554], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
