# Current Status of Translations
```
cs.po: 11.6271% done - 318 translated messages, 153 fuzzy translations, 2264 untranslated messages.
da.po: 11.7733% done - 322 translated messages, 422 fuzzy translations, 1991 untranslated messages.
de.po: 99.9634% done - 2734 translated messages, 1 fuzzy translation.
en_GB.po: 73.9305% done - 2022 translated messages, 415 fuzzy translations, 298 untranslated messages.
es.po: 99.9634% done - 2734 translated messages, 1 fuzzy translation.
et_EE.po: 93.5283% done - 2558 translated messages, 48 fuzzy translations, 129 untranslated messages.
fi.po: 5.7404% done - 157 translated messages, 42 fuzzy translations, 2536 untranslated messages.
fr.po: 86.6179% done - 2369 translated messages, 158 fuzzy translations, 208 untranslated messages.
fy.po: 6.17916% done - 169 translated messages, 54 fuzzy translations, 2512 untranslated messages.
ga.po: 2.19378% done - 60 translated messages, 31 fuzzy translations, 2644 untranslated messages.
hr.po: 58.6472% done - 1604 translated messages, 69 fuzzy translations, 1062 untranslated messages.
it.po: 98.8665% done - 2704 translated messages, 19 fuzzy translations, 12 untranslated messages.
ko.po: 99.9634% done - 2734 translated messages, 1 fuzzy translation.
la.po: 0.182815% done - 5 translated messages, 48 fuzzy translations, 2682 untranslated messages.
lt.po: 2.04753% done - 56 translated messages, 33 fuzzy translations, 2646 untranslated messages.
nb.po: 5.37477% done - 147 translated messages, 99 fuzzy translations, 2489 untranslated messages.
nl.po: 43.8757% done - 1200 translated messages, 278 fuzzy translations, 1257 untranslated messages.
pl.po: 100% done - 2735 translated messages.
pt_BR.po: 99.9269% done - 2733 translated messages, 2 untranslated messages.
pt.po: 83.2176% done - 2276 translated messages, 220 fuzzy translations, 239 untranslated messages.
ro.po: 54.6252% done - 1494 translated messages, 1241 untranslated messages.
ru.po: 93.1261% done - 2547 translated messages, 53 fuzzy translations, 135 untranslated messages.
sk.po: 17.4771% done - 478 translated messages, 20 fuzzy translations, 2237 untranslated messages.
sl.po: 83.3638% done - 2280 translated messages, 212 fuzzy translations, 243 untranslated messages.
tr.po: 99.9634% done - 2734 translated messages, 1 fuzzy translation.
uk_UA.po: 89.5064% done - 2448 translated messages, 74 fuzzy translations, 213 untranslated messages.
zh_CN.po: 15.3199% done - 419 translated messages, 196 fuzzy translations, 2120 untranslated messages.
zh_TW.po: 80.3656% done - 2198 translated messages, 263 fuzzy translations, 274 untranslated messages.
```
Statistics for 2.3, done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
