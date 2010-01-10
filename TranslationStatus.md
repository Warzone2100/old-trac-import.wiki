# Current Status of Translations
```
cs.po: 13.5741% done - 327 translated messages, 117 fuzzy translations, 1965 untranslated messages.
da.po: 13.7401% done - 331 translated messages, 351 fuzzy translations, 1727 untranslated messages.
de.po: 100% done - 2409 translated messages.
en_GB.po: 85.2221% done - 2053 translated messages, 273 fuzzy translations, 83 untranslated messages.
es.po: 85.3466% done - 2056 translated messages, 273 fuzzy translations, 80 untranslated messages.
et_EE.po: 99.6264% done - 2400 translated messages, 9 fuzzy translations.
fi.po: 7.05687% done - 170 translated messages, 22 fuzzy translations, 2217 untranslated messages.
fr.po: 93.1922% done - 2245 translated messages, 124 fuzzy translations, 40 untranslated messages.
fy.po: 7.51349% done - 181 translated messages, 46 fuzzy translations, 2182 untranslated messages.
ga.po: 2.82275% done - 68 translated messages, 30 fuzzy translations, 2311 untranslated messages.
it.po: 98.3811% done - 2370 translated messages, 28 fuzzy translations, 11 untranslated messages.
la.po: 0.207555% done - 5 translated messages, 36 fuzzy translations, 2368 untranslated messages.
lt.po: 2.6567% done - 64 translated messages, 29 fuzzy translations, 2316 untranslated messages.
nb.po: 6.51723% done - 157 translated messages, 83 fuzzy translations, 2169 untranslated messages.
nl.po: 51.3491% done - 1237 translated messages, 171 fuzzy translations, 1001 untranslated messages.
pl.po: 99.2528% done - 2391 translated messages, 9 fuzzy translations, 9 untranslated messages.
pt_BR.po: 98.5471% done - 2374 translated messages, 25 fuzzy translations, 10 untranslated messages.
pt.po: 96.6791% done - 2329 translated messages, 67 fuzzy translations, 13 untranslated messages.
ro.po: 0.705687% done - 17 translated messages, 19 fuzzy translations, 2373 untranslated messages.
ru.po: 98.3811% done - 2370 translated messages, 28 fuzzy translations, 11 untranslated messages.
sl.po: 96.8037% done - 2332 translated messages, 59 fuzzy translations, 18 untranslated messages.
uk_UA.po: 19.9668% done - 481 translated messages, 35 fuzzy translations, 1893 untranslated messages.
zh_CN.po: 17.7667% done - 428 translated messages, 137 fuzzy translations, 1844 untranslated messages.
zh_TW.po: 92.7356% done - 2234 translated messages, 118 fuzzy translations, 57 untranslated messages.
```
Statistics for 2.3 as of [9072], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
