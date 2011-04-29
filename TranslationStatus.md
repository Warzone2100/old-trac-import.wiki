# Current Status of Translations
```
ca_ES.po: 98.8296% done - 2702 translated messages, 30 fuzzy translations, 2 untranslated messages.
cs.po: 11.6313% done - 318 translated messages, 152 fuzzy translations, 2264 untranslated messages.
da.po: 11.741% done - 321 translated messages, 422 fuzzy translations, 1991 untranslated messages.
de.po: 99.8903% done - 2731 translated messages, 1 fuzzy translation, 2 untranslated messages.
en_GB.po: 73.8844% done - 2020 translated messages, 414 fuzzy translations, 300 untranslated messages.
es.po: 99.7805% done - 2728 translated messages, 4 fuzzy translations, 2 untranslated messages.
et_EE.po: 93.4528% done - 2555 translated messages, 48 fuzzy translations, 131 untranslated messages.
fi.po: 5.7425% done - 157 translated messages, 42 fuzzy translations, 2535 untranslated messages.
fr.po: 86.7959% done - 2373 translated messages, 162 fuzzy translations, 199 untranslated messages.
fy.po: 6.14484% done - 168 translated messages, 54 fuzzy translations, 2512 untranslated messages.
ga.po: 2.19459% done - 60 translated messages, 31 fuzzy translations, 2643 untranslated messages.
hr.po: 58.632% done - 1603 translated messages, 69 fuzzy translations, 1062 untranslated messages.
hu.po: 16.6057% done - 454 translated messages, 2280 untranslated messages.
it.po: 99.9268% done - 2732 translated messages, 2 untranslated messages.
ko.po: 99.8903% done - 2731 translated messages, 1 fuzzy translation, 2 untranslated messages.
la.po: 0.182882% done - 5 translated messages, 48 fuzzy translations, 2681 untranslated messages.
lt.po: 2.0117% done - 55 translated messages, 33 fuzzy translations, 2646 untranslated messages.
nb.po: 5.37674% done - 147 translated messages, 99 fuzzy translations, 2488 untranslated messages.
nl.po: 43.8552% done - 1199 translated messages, 277 fuzzy translations, 1258 untranslated messages.
pl.po: 99.8903% done - 2731 translated messages, 1 fuzzy translation, 2 untranslated messages.
pt_BR.po: 99.9268% done - 2732 translated messages, 2 untranslated messages.
pt.po: 88.9173% done - 2431 translated messages, 219 fuzzy translations, 84 untranslated messages.
ro.po: 54.5355% done - 1491 translated messages, 1243 untranslated messages.
ru.po: 99.8903% done - 2731 translated messages, 1 fuzzy translation, 2 untranslated messages.
sk.po: 17.447% done - 477 translated messages, 20 fuzzy translations, 2237 untranslated messages.
sl.po: 83.3211% done - 2278 translated messages, 211 fuzzy translations, 245 untranslated messages.
tr.po: 99.744% done - 2727 translated messages, 5 fuzzy translations, 2 untranslated messages.
uk_UA.po: 89.466% done - 2446 translated messages, 73 fuzzy translations, 215 untranslated messages.
zh_CN.po: 15.289% done - 418 translated messages, 196 fuzzy translations, 2120 untranslated messages.
zh_TW.po: 80.3219% done - 2196 translated messages, 262 fuzzy translations, 276 untranslated messages.
```
Statistics for 2.3, done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
