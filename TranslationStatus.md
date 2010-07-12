# Current Status of Translations
```
cs.po: 11.8455% done - 319 translated messages, 138 fuzzy translations, 2236 untranslated messages.
da.po: 12.1426% done - 327 translated messages, 399 fuzzy translations, 1967 untranslated messages.
de.po: 100% done - 2693 translated messages.
en_GB.po: 75.7891% done - 2041 translated messages, 385 fuzzy translations, 267 untranslated messages.
es.po: 100% done - 2693 translated messages.
et_EE.po: 96.3238% done - 2594 translated messages, 99 untranslated messages.
fi.po: 5.86706% done - 158 translated messages, 27 fuzzy translations, 2508 untranslated messages.
fr.po: 89.1942% done - 2402 translated messages, 114 fuzzy translations, 177 untranslated messages.
fy.po: 6.38693% done - 172 translated messages, 44 fuzzy translations, 2477 untranslated messages.
ga.po: 2.228% done - 60 translated messages, 26 fuzzy translations, 2607 untranslated messages.
hr.po: 60.5644% done - 1631 translated messages, 25 fuzzy translations, 1037 untranslated messages.
it.po: 100% done - 2693 translated messages.
la.po: 0.185667% done - 5 translated messages, 50 fuzzy translations, 2638 untranslated messages.
lt.po: 2.07947% done - 56 translated messages, 27 fuzzy translations, 2610 untranslated messages.
nb.po: 5.53286% done - 149 translated messages, 86 fuzzy translations, 2458 untranslated messages.
nl.po: 44.9684% done - 1211 translated messages, 246 fuzzy translations, 1236 untranslated messages.
pl.po: 100% done - 2693 translated messages.
pt_BR.po: 99.8886% done - 2690 translated messages, 2 fuzzy translations, 1 untranslated message.
pt.po: 85.6294% done - 2306 translated messages, 178 fuzzy translations, 209 untranslated messages.
ro.po: 0.3342% done - 9 translated messages, 14 fuzzy translations, 2670 untranslated messages.
ru.po: 95.9525% done - 2584 translated messages, 5 fuzzy translations, 104 untranslated messages.
sl.po: 85.7779% done - 2310 translated messages, 170 fuzzy translations, 213 untranslated messages.
uk_UA.po: 92.2763% done - 2485 translated messages, 26 fuzzy translations, 182 untranslated messages.
zh_CN.po: 15.596% done - 420 translated messages, 179 fuzzy translations, 2094 untranslated messages.
zh_TW.po: 82.1389% done - 2212 translated messages, 230 fuzzy translations, 251 untranslated messages.
```
Statistics for 2.3 as of [11162], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
