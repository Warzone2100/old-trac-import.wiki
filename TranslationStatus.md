# Current Status of Translations
```
ca_ES.po: 98.9019% done - 2702 translated messages, 30 fuzzy translations.
cs.po: 11.6398% done - 318 translated messages, 152 fuzzy translations, 2262 untranslated messages.
da.po: 11.7496% done - 321 translated messages, 422 fuzzy translations, 1989 untranslated messages.
de.po: 99.9634% done - 2731 translated messages, 1 fuzzy translation.
en_GB.po: 73.9385% done - 2020 translated messages, 414 fuzzy translations, 298 untranslated messages.
es.po: 99.8536% done - 2728 translated messages, 4 fuzzy translations.
et_EE.po: 93.5212% done - 2555 translated messages, 48 fuzzy translations, 129 untranslated messages.
fi.po: 5.74671% done - 157 translated messages, 42 fuzzy translations, 2533 untranslated messages.
fr.po: 86.8594% done - 2373 translated messages, 162 fuzzy translations, 197 untranslated messages.
fy.po: 6.14934% done - 168 translated messages, 54 fuzzy translations, 2510 untranslated messages.
ga.po: 2.19619% done - 60 translated messages, 31 fuzzy translations, 2641 untranslated messages.
hr.po: 58.675% done - 1603 translated messages, 69 fuzzy translations, 1060 untranslated messages.
hu.po: 16.6179% done - 454 translated messages, 2278 untranslated messages.
it.po: 100% done - 2732 translated messages.
ko.po: 99.9634% done - 2731 translated messages, 1 fuzzy translation.
la.po: 0.183016% done - 5 translated messages, 48 fuzzy translations, 2679 untranslated messages.
lt.po: 2.01318% done - 55 translated messages, 33 fuzzy translations, 2644 untranslated messages.
nb.po: 5.38067% done - 147 translated messages, 99 fuzzy translations, 2486 untranslated messages.
nl.po: 43.8873% done - 1199 translated messages, 277 fuzzy translations, 1256 untranslated messages.
pl.po: 99.9634% done - 2731 translated messages, 1 fuzzy translation.
pt_BR.po: 100% done - 2732 translated messages.
pt.po: 88.9824% done - 2431 translated messages, 219 fuzzy translations, 82 untranslated messages.
ro.po: 54.5754% done - 1491 translated messages, 1241 untranslated messages.
ru.po: 99.9634% done - 2731 translated messages, 1 fuzzy translation.
sk.po: 17.4597% done - 477 translated messages, 20 fuzzy translations, 2235 untranslated messages.
sl.po: 83.3821% done - 2278 translated messages, 211 fuzzy translations, 243 untranslated messages.
tr.po: 99.817% done - 2727 translated messages, 5 fuzzy translations.
uk_UA.po: 89.5315% done - 2446 translated messages, 73 fuzzy translations, 213 untranslated messages.
zh_CN.po: 15.3001% done - 418 translated messages, 196 fuzzy translations, 2118 untranslated messages.
zh_TW.po: 80.3807% done - 2196 translated messages, 262 fuzzy translations, 274 untranslated messages.
```
Statistics for 2.3, done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
