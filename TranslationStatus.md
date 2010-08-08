# Current Status of Translations
```
cs.po: 11.8631% done - 319 translated messages, 140 fuzzy translations, 2230 untranslated messages.
da.po: 12.1607% done - 327 translated messages, 401 fuzzy translations, 1961 untranslated messages.
de.po: 100% done - 2689 translated messages.
en_GB.po: 75.5299% done - 2031 translated messages, 387 fuzzy translations, 271 untranslated messages.
es.po: 99.7769% done - 2683 translated messages, 2 fuzzy translations, 4 untranslated messages.
et_EE.po: 96.0952% done - 2584 translated messages, 2 fuzzy translations, 103 untranslated messages.
fi.po: 5.87579% done - 158 translated messages, 29 fuzzy translations, 2502 untranslated messages.
fr.po: 88.955% done - 2392 translated messages, 116 fuzzy translations, 181 untranslated messages.
fy.po: 6.39643% done - 172 translated messages, 45 fuzzy translations, 2472 untranslated messages.
ga.po: 2.23131% done - 60 translated messages, 27 fuzzy translations, 2602 untranslated messages.
hr.po: 60.5801% done - 1629 translated messages, 27 fuzzy translations, 1033 untranslated messages.
it.po: 99.7769% done - 2683 translated messages, 2 fuzzy translations, 4 untranslated messages.
ko.po: 29.6393% done - 797 translated messages, 16 fuzzy translations, 1876 untranslated messages.
la.po: 0.185943% done - 5 translated messages, 50 fuzzy translations, 2634 untranslated messages.
lt.po: 2.08256% done - 56 translated messages, 28 fuzzy translations, 2605 untranslated messages.
nb.po: 5.54109% done - 149 translated messages, 87 fuzzy translations, 2453 untranslated messages.
nl.po: 44.9981% done - 1210 translated messages, 248 fuzzy translations, 1231 untranslated messages.
pl.po: 100% done - 2689 translated messages.
pt_BR.po: 99.8141% done - 2684 translated messages, 4 fuzzy translations, 1 untranslated message.
pt.po: 85.3849% done - 2296 translated messages, 180 fuzzy translations, 213 untranslated messages.
ro.po: 0.334697% done - 9 translated messages, 15 fuzzy translations, 2665 untranslated messages.
ru.po: 95.7233% done - 2574 translated messages, 7 fuzzy translations, 108 untranslated messages.
sl.po: 85.5337% done - 2300 translated messages, 172 fuzzy translations, 217 untranslated messages.
uk_UA.po: 92.0417% done - 2475 translated messages, 28 fuzzy translations, 186 untranslated messages.
zh_CN.po: 15.6192% done - 420 translated messages, 180 fuzzy translations, 2089 untranslated messages.
zh_TW.po: 82.1495% done - 2209 translated messages, 232 fuzzy translations, 248 untranslated messages.
```
Statistics for 2.3 as of [11364], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
