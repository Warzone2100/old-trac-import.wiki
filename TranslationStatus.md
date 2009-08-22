# Current Status of Translations
```
cs.po: 13.9486% done - 331 translated messages, 103 fuzzy translations, 1939 untranslated messages.
da.po: 14.1593% done - 336 translated messages, 325 fuzzy translations, 1712 untranslated messages.
de.po: 100% done - 2373 translated messages.
en_GB.po: 86.8521% done - 2061 translated messages, 243 fuzzy translations, 69 untranslated messages.
es.po: 86.9785% done - 2064 translated messages, 243 fuzzy translations, 66 untranslated messages.
fi.po: 3.96123% done - 94 translated messages, 32 fuzzy translations, 2247 untranslated messages.
fr.po: 93.721% done - 2224 translated messages, 78 fuzzy translations, 71 untranslated messages.
fy.po: 7.83818% done - 186 translated messages, 36 fuzzy translations, 2151 untranslated messages.
ga.po: 3.07627% done - 73 translated messages, 22 fuzzy translations, 2278 untranslated messages.
it.po: 99.2415% done - 2355 translated messages, 13 fuzzy translations, 5 untranslated messages.
la.po: 0.210704% done - 5 translated messages, 34 fuzzy translations, 2334 untranslated messages.
lt.po: 2.78129% done - 66 translated messages, 27 fuzzy translations, 2280 untranslated messages.
nb.po: 6.86894% done - 163 translated messages, 71 fuzzy translations, 2139 untranslated messages.
nl.po: 46.0598% done - 1093 translated messages, 141 fuzzy translations, 1139 untranslated messages.
pl.po: 89.0013% done - 2112 translated messages, 219 fuzzy translations, 42 untranslated messages.
pt_BR.po: 96.9659% done - 2301 translated messages, 48 fuzzy translations, 24 untranslated messages.
pt.po: 98.9043% done - 2347 translated messages, 25 fuzzy translations, 1 untranslated message.
ro.po: 0.800674% done - 19 translated messages, 18 fuzzy translations, 2336 untranslated messages.
ru.po: 100% done - 2365 translated messages.
sl.po: 99.2415% done - 2355 translated messages, 13 fuzzy translations, 5 untranslated messages.
zh_CN.po: 18.3734% done - 436 translated messages, 117 fuzzy translations, 1820 untranslated messages.
zh_TW.po: 94.901% done - 2252 translated messages, 77 fuzzy translations, 44 untranslated messages.
```
Statistics for 2.2 as of [8036], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
