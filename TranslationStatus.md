# Current Status of Translations
```
cs.po: 11.8192% done - 319 translated messages, 140 fuzzy translations, 2240 untranslated messages.
da.po: 12.1156% done - 327 translated messages, 401 fuzzy translations, 1971 untranslated messages.
de.po: 100% done - 2699 translated messages.
en_GB.po: 75.6206% done - 2041 translated messages, 387 fuzzy translations, 271 untranslated messages.
es.po: 99.7777% done - 2693 translated messages, 2 fuzzy translations, 4 untranslated messages.
et_EE.po: 96.1097% done - 2594 translated messages, 2 fuzzy translations, 103 untranslated messages.
fi.po: 5.85402% done - 158 translated messages, 29 fuzzy translations, 2512 untranslated messages.
fr.po: 88.9959% done - 2402 translated messages, 116 fuzzy translations, 181 untranslated messages.
fy.po: 6.37273% done - 172 translated messages, 45 fuzzy translations, 2482 untranslated messages.
ga.po: 2.22305% done - 60 translated messages, 27 fuzzy translations, 2612 untranslated messages.
hr.po: 60.4298% done - 1631 translated messages, 27 fuzzy translations, 1041 untranslated messages.
it.po: 99.7777% done - 2693 translated messages, 2 fuzzy translations, 4 untranslated messages.
ko.po: 10.967% done - 296 translated messages, 7 fuzzy translations, 2396 untranslated messages.
la.po: 0.185254% done - 5 translated messages, 50 fuzzy translations, 2644 untranslated messages.
lt.po: 2.07484% done - 56 translated messages, 28 fuzzy translations, 2615 untranslated messages.
nb.po: 5.52056% done - 149 translated messages, 87 fuzzy translations, 2463 untranslated messages.
nl.po: 44.8685% done - 1211 translated messages, 248 fuzzy translations, 1240 untranslated messages.
pl.po: 100% done - 2699 translated messages.
pt_BR.po: 99.6665% done - 2690 translated messages, 4 fuzzy translations, 5 untranslated messages.
pt.po: 85.4391% done - 2306 translated messages, 180 fuzzy translations, 213 untranslated messages.
ro.po: 0.333457% done - 9 translated messages, 15 fuzzy translations, 2675 untranslated messages.
ru.po: 95.7392% done - 2584 translated messages, 7 fuzzy translations, 108 untranslated messages.
sl.po: 85.5873% done - 2310 translated messages, 172 fuzzy translations, 217 untranslated messages.
uk_UA.po: 92.0711% done - 2485 translated messages, 28 fuzzy translations, 186 untranslated messages.
zh_CN.po: 15.5613% done - 420 translated messages, 180 fuzzy translations, 2099 untranslated messages.
zh_TW.po: 81.9563% done - 2212 translated messages, 232 fuzzy translations, 255 untranslated messages.
```
Statistics for 2.3 as of [11278], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
