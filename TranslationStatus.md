# Current Status of Translations
```
cs.po: 13.2068% done - 327 translated messages, 133 fuzzy translations, 2016 untranslated messages.
da.po: 13.2876% done - 329 translated messages, 372 fuzzy translations, 1775 untranslated messages.
de.po: 97.1325% done - 2405 translated messages, 55 fuzzy translations, 16 untranslated messages.
en_GB.po: 82.6737% done - 2047 translated messages, 329 fuzzy translations, 100 untranslated messages.
es.po: 99.9596% done - 2475 translated messages, 1 fuzzy translation.
et_EE.po: 96.769% done - 2396 translated messages, 58 fuzzy translations, 22 untranslated messages.
fi.po: 6.86591% done - 170 translated messages, 29 fuzzy translations, 2277 untranslated messages.
fr.po: 90.3473% done - 2237 translated messages, 177 fuzzy translations, 62 untranslated messages.
fy.po: 7.2294% done - 179 translated messages, 50 fuzzy translations, 2247 untranslated messages.
ga.po: 2.74637% done - 68 translated messages, 33 fuzzy translations, 2375 untranslated messages.
hr.po: 12.399% done - 307 translated messages, 3 fuzzy translations, 2166 untranslated messages.
it.po: 95.3554% done - 2361 translated messages, 82 fuzzy translations, 33 untranslated messages.
la.po: 0.201939% done - 5 translated messages, 42 fuzzy translations, 2429 untranslated messages.
lt.po: 2.58481% done - 64 translated messages, 32 fuzzy translations, 2380 untranslated messages.
nb.po: 6.34087% done - 157 translated messages, 92 fuzzy translations, 2227 untranslated messages.
nl.po: 49.7173% done - 1231 translated messages, 208 fuzzy translations, 1037 untranslated messages.
pl.po: 99.9192% done - 2474 translated messages, 2 fuzzy translations.
pt_BR.po: 95.517% done - 2365 translated messages, 79 fuzzy translations, 32 untranslated messages.
pt.po: 93.7803% done - 2322 translated messages, 121 fuzzy translations, 33 untranslated messages.
ro.po: 0.686591% done - 17 translated messages, 20 fuzzy translations, 2439 untranslated messages.
ru.po: 95.3554% done - 2361 translated messages, 82 fuzzy translations, 33 untranslated messages.
sl.po: 93.9015% done - 2325 translated messages, 113 fuzzy translations, 38 untranslated messages.
uk_UA.po: 19.3861% done - 480 translated messages, 55 fuzzy translations, 1941 untranslated messages.
zh_CN.po: 17.2859% done - 428 translated messages, 156 fuzzy translations, 1892 untranslated messages.
zh_TW.po: 89.9838% done - 2228 translated messages, 174 fuzzy translations, 74 untranslated messages.
```
Statistics for 2.3 as of [9477], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
