# Current Status of Translations
```
cs.po: 13.5292% done - 327 translated messages, 118 fuzzy translations, 1972 untranslated messages.
da.po: 13.6119% done - 329 translated messages, 351 fuzzy translations, 1737 untranslated messages.
de.po: 99.7518% done - 2411 translated messages, 1 fuzzy translation, 5 untranslated messages.
en_GB.po: 84.7745% done - 2049 translated messages, 276 fuzzy translations, 92 untranslated messages.
es.po: 87.8362% done - 2123 translated messages, 276 fuzzy translations, 18 untranslated messages.
et_EE.po: 99.3794% done - 2402 translated messages, 4 fuzzy translations, 11 untranslated messages.
fi.po: 7.03351% done - 170 translated messages, 22 fuzzy translations, 2225 untranslated messages.
fr.po: 92.6769% done - 2240 translated messages, 126 fuzzy translations, 51 untranslated messages.
fy.po: 7.40588% done - 179 translated messages, 47 fuzzy translations, 2191 untranslated messages.
ga.po: 2.81341% done - 68 translated messages, 30 fuzzy translations, 2319 untranslated messages.
it.po: 97.8486% done - 2365 translated messages, 30 fuzzy translations, 22 untranslated messages.
la.po: 0.206868% done - 5 translated messages, 36 fuzzy translations, 2376 untranslated messages.
lt.po: 2.64791% done - 64 translated messages, 29 fuzzy translations, 2324 untranslated messages.
nb.po: 6.49566% done - 157 translated messages, 84 fuzzy translations, 2176 untranslated messages.
nl.po: 51.055% done - 1234 translated messages, 172 fuzzy translations, 1011 untranslated messages.
pl.po: 98.676% done - 2385 translated messages, 13 fuzzy translations, 19 untranslated messages.
pt_BR.po: 98.0141% done - 2369 translated messages, 27 fuzzy translations, 21 untranslated messages.
pt.po: 96.1936% done - 2325 translated messages, 70 fuzzy translations, 22 untranslated messages.
ro.po: 0.703351% done - 17 translated messages, 19 fuzzy translations, 2381 untranslated messages.
ru.po: 97.8486% done - 2365 translated messages, 30 fuzzy translations, 22 untranslated messages.
sl.po: 96.3177% done - 2328 translated messages, 62 fuzzy translations, 27 untranslated messages.
uk_UA.po: 19.9007% done - 481 translated messages, 35 fuzzy translations, 1901 untranslated messages.
zh_CN.po: 17.7079% done - 428 translated messages, 139 fuzzy translations, 1850 untranslated messages.
zh_TW.po: 92.2631% done - 2230 translated messages, 121 fuzzy translations, 66 untranslated messages.
```
Statistics for 2.3 as of [9366], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
