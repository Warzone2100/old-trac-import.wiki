# Current Status of Translations
```
cs.po: 13.1961% done - 327 translated messages, 132 fuzzy translations, 2019 untranslated messages.
da.po: 13.2768% done - 329 translated messages, 372 fuzzy translations, 1777 untranslated messages.
de.po: 97.1751% done - 2408 translated messages, 54 fuzzy translations, 16 untranslated messages.
en_GB.po: 82.6069% done - 2047 translated messages, 328 fuzzy translations, 103 untranslated messages.
es.po: 97.4173% done - 2414 translated messages, 53 fuzzy translations, 11 untranslated messages.
et_EE.po: 96.8119% done - 2399 translated messages, 57 fuzzy translations, 22 untranslated messages.
fi.po: 6.86037% done - 170 translated messages, 28 fuzzy translations, 2280 untranslated messages.
fr.po: 90.3148% done - 2238 translated messages, 178 fuzzy translations, 62 untranslated messages.
fy.po: 7.22357% done - 179 translated messages, 49 fuzzy translations, 2250 untranslated messages.
ga.po: 2.74415% done - 68 translated messages, 32 fuzzy translations, 2378 untranslated messages.
it.po: 95.3188% done - 2362 translated messages, 83 fuzzy translations, 33 untranslated messages.
la.po: 0.201776% done - 5 translated messages, 42 fuzzy translations, 2431 untranslated messages.
lt.po: 2.58273% done - 64 translated messages, 31 fuzzy translations, 2383 untranslated messages.
nb.po: 6.33575% done - 157 translated messages, 91 fuzzy translations, 2230 untranslated messages.
nl.po: 49.7175% done - 1232 translated messages, 209 fuzzy translations, 1037 untranslated messages.
pl.po: 96.1259% done - 2382 translated messages, 66 fuzzy translations, 30 untranslated messages.
pt_BR.po: 95.4802% done - 2366 translated messages, 80 fuzzy translations, 32 untranslated messages.
pt.po: 93.745% done - 2323 translated messages, 122 fuzzy translations, 33 untranslated messages.
ro.po: 0.686037% done - 17 translated messages, 19 fuzzy translations, 2442 untranslated messages.
ru.po: 95.3188% done - 2362 translated messages, 83 fuzzy translations, 33 untranslated messages.
sl.po: 93.866% done - 2326 translated messages, 114 fuzzy translations, 38 untranslated messages.
uk_UA.po: 19.4108% done - 481 translated messages, 56 fuzzy translations, 1941 untranslated messages.
zh_CN.po: 17.272% done - 428 translated messages, 155 fuzzy translations, 1895 untranslated messages.
zh_TW.po: 89.9112% done - 2228 translated messages, 173 fuzzy translations, 77 untranslated messages.
```
Statistics for 2.3 as of [9410], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
