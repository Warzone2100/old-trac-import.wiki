# Current Status of Translations
```
cs.po: 11.8323% done - 319 translated messages, 139 fuzzy translations, 2238 untranslated messages.
da.po: 12.1291% done - 327 translated messages, 400 fuzzy translations, 1969 untranslated messages.
de.po: 99.8887% done - 2693 translated messages, 1 fuzzy translation, 2 untranslated messages.
en_GB.po: 75.7047% done - 2041 translated messages, 386 fuzzy translations, 269 untranslated messages.
es.po: 99.8887% done - 2693 translated messages, 1 fuzzy translation, 2 untranslated messages.
et_EE.po: 96.2166% done - 2594 translated messages, 1 fuzzy translation, 101 untranslated messages.
fi.po: 5.86053% done - 158 translated messages, 28 fuzzy translations, 2510 untranslated messages.
fr.po: 89.095% done - 2402 translated messages, 115 fuzzy translations, 179 untranslated messages.
fy.po: 6.37982% done - 172 translated messages, 44 fuzzy translations, 2480 untranslated messages.
ga.po: 2.22552% done - 60 translated messages, 26 fuzzy translations, 2610 untranslated messages.
hr.po: 60.497% done - 1631 translated messages, 26 fuzzy translations, 1039 untranslated messages.
it.po: 99.8887% done - 2693 translated messages, 1 fuzzy translation, 2 untranslated messages.
la.po: 0.18546% done - 5 translated messages, 50 fuzzy translations, 2641 untranslated messages.
lt.po: 2.07715% done - 56 translated messages, 27 fuzzy translations, 2613 untranslated messages.
nb.po: 5.52671% done - 149 translated messages, 86 fuzzy translations, 2461 untranslated messages.
nl.po: 44.9184% done - 1211 translated messages, 247 fuzzy translations, 1238 untranslated messages.
pl.po: 99.8887% done - 2693 translated messages, 1 fuzzy translation, 2 untranslated messages.
pt_BR.po: 99.7774% done - 2690 translated messages, 3 fuzzy translations, 3 untranslated messages.
pt.po: 85.5341% done - 2306 translated messages, 179 fuzzy translations, 211 untranslated messages.
ro.po: 0.333828% done - 9 translated messages, 14 fuzzy translations, 2673 untranslated messages.
ru.po: 95.8457% done - 2584 translated messages, 6 fuzzy translations, 106 untranslated messages.
sl.po: 85.6825% done - 2310 translated messages, 171 fuzzy translations, 215 untranslated messages.
uk_UA.po: 92.1736% done - 2485 translated messages, 27 fuzzy translations, 184 untranslated messages.
zh_CN.po: 15.5786% done - 420 translated messages, 179 fuzzy translations, 2097 untranslated messages.
zh_TW.po: 82.0475% done - 2212 translated messages, 231 fuzzy translations, 253 untranslated messages.
```
Statistics for 2.3 as of [11278], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
