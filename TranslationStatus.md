# Current Status of Translations
```
cs.po: 11.7127% done - 318 translated messages, 146 fuzzy translations, 2251 untranslated messages.
da.po: 11.86% done - 322 translated messages, 417 fuzzy translations, 1976 untranslated messages.
de.po: 99.779% done - 2709 translated messages, 5 fuzzy translations, 1 untranslated message.
en_GB.po: 74.5488% done - 2024 translated messages, 406 fuzzy translations, 285 untranslated messages.
es.po: 98.4899% done - 2674 translated messages, 23 fuzzy translations, 18 untranslated messages.
et_EE.po: 94.8803% done - 2576 translated messages, 23 fuzzy translations, 116 untranslated messages.
fi.po: 5.78269% done - 157 translated messages, 34 fuzzy translations, 2524 untranslated messages.
fr.po: 87.7716% done - 2383 translated messages, 137 fuzzy translations, 195 untranslated messages.
fy.po: 6.22468% done - 169 translated messages, 48 fuzzy translations, 2498 untranslated messages.
ga.po: 2.20994% done - 60 translated messages, 29 fuzzy translations, 2626 untranslated messages.
hr.po: 59.7053% done - 1621 translated messages, 47 fuzzy translations, 1047 untranslated messages.
it.po: 98.4899% done - 2674 translated messages, 23 fuzzy translations, 18 untranslated messages.
ko.po: 88.9503% done - 2415 translated messages, 26 fuzzy translations, 274 untranslated messages.
la.po: 0.184162% done - 5 translated messages, 50 fuzzy translations, 2660 untranslated messages.
lt.po: 2.06262% done - 56 translated messages, 29 fuzzy translations, 2630 untranslated messages.
nb.po: 5.41436% done - 147 translated messages, 91 fuzzy translations, 2477 untranslated messages.
nl.po: 44.3094% done - 1203 translated messages, 268 fuzzy translations, 1244 untranslated messages.
pl.po: 98.7109% done - 2680 translated messages, 21 fuzzy translations, 14 untranslated messages.
pt_BR.po: 98.5635% done - 2676 translated messages, 25 fuzzy translations, 14 untranslated messages.
pt.po: 84.2726% done - 2288 translated messages, 201 fuzzy translations, 226 untranslated messages.
ro.po: 0.331492% done - 9 translated messages, 15 fuzzy translations, 2691 untranslated messages.
ru.po: 94.4751% done - 2565 translated messages, 28 fuzzy translations, 122 untranslated messages.
sk.po: 17.8269% done - 484 translated messages, 7 fuzzy translations, 2224 untranslated messages.
sl.po: 84.4199% done - 2292 translated messages, 193 fuzzy translations, 230 untranslated messages.
uk_UA.po: 90.8287% done - 2466 translated messages, 49 fuzzy translations, 200 untranslated messages.
zh_CN.po: 15.4328% done - 419 translated messages, 186 fuzzy translations, 2110 untranslated messages.
zh_TW.po: 81.105% done - 2202 translated messages, 252 fuzzy translations, 261 untranslated messages.
```
Statistics for 2.3 as of [11524], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
