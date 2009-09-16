# Current Status of Translations
```
cs.po: 13.876% done - 329 translated messages, 101 fuzzy translations, 1941 untranslated messages.
da.po: 14.1712% done - 336 translated messages, 326 fuzzy translations, 1709 untranslated messages.
de.po: 100% done - 2371 translated messages.
en_GB.po: 86.841% done - 2059 translated messages, 244 fuzzy translations, 68 untranslated messages.
es.po: 86.9675% done - 2062 translated messages, 244 fuzzy translations, 65 untranslated messages.
et_EE.po: 97.3019% done - 2308 translated messages, 34 fuzzy translations, 30 untranslated messages.
fi.po: 3.88022% done - 92 translated messages, 28 fuzzy translations, 2251 untranslated messages.
fr.po: 93.4627% done - 2216 translated messages, 84 fuzzy translations, 71 untranslated messages.
fy.po: 7.76044% done - 184 translated messages, 32 fuzzy translations, 2155 untranslated messages.
ga.po: 2.99452% done - 71 translated messages, 18 fuzzy translations, 2282 untranslated messages.
it.po: 98.9878% done - 2347 translated messages, 19 fuzzy translations, 5 untranslated messages.
la.po: 0.210881% done - 5 translated messages, 35 fuzzy translations, 2331 untranslated messages.
lt.po: 2.69928% done - 64 translated messages, 23 fuzzy translations, 2284 untranslated messages.
nb.po: 6.79038% done - 161 translated messages, 69 fuzzy translations, 2141 untranslated messages.
nl.po: 45.7613% done - 1085 translated messages, 143 fuzzy translations, 1143 untranslated messages.
pl.po: 88.7389% done - 2104 translated messages, 225 fuzzy translations, 42 untranslated messages.
pt_BR.po: 96.7102% done - 2293 translated messages, 54 fuzzy translations, 24 untranslated messages.
pt.po: 98.6925% done - 2340 translated messages, 30 fuzzy translations, 1 untranslated message.
ro.po: 0.716997% done - 17 translated messages, 14 fuzzy translations, 2340 untranslated messages.
ru.po: 99.7469% done - 2365 translated messages, 6 fuzzy translations.
sl.po: 98.9878% done - 2347 translated messages, 19 fuzzy translations, 5 untranslated messages.
zh_CN.po: 18.3045% done - 434 translated messages, 113 fuzzy translations, 1824 untranslated messages.
zh_TW.po: 94.6436% done - 2244 translated messages, 83 fuzzy translations, 44 untranslated messages.
```
Statistics for 2.2 as of [8153], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
