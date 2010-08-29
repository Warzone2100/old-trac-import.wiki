# Current Status of Translations
```
cs.po: 11.6441% done - 318 translated messages, 154 fuzzy translations, 2259 untranslated messages.
da.po: 11.7906% done - 322 translated messages, 425 fuzzy translations, 1984 untranslated messages.
de.po: 100% done - 2731 translated messages.
en_GB.po: 74.112% done - 2024 translated messages, 414 fuzzy translations, 293 untranslated messages.
es.po: 97.9129% done - 2674 translated messages, 31 fuzzy translations, 26 untranslated messages.
et_EE.po: 94.3244% done - 2576 translated messages, 31 fuzzy translations, 124 untranslated messages.
fi.po: 5.74881% done - 157 translated messages, 42 fuzzy translations, 2532 untranslated messages.
fr.po: 87.2574% done - 2383 translated messages, 145 fuzzy translations, 203 untranslated messages.
fy.po: 6.18821% done - 169 translated messages, 54 fuzzy translations, 2508 untranslated messages.
ga.po: 2.197% done - 60 translated messages, 31 fuzzy translations, 2640 untranslated messages.
hr.po: 59.3555% done - 1621 translated messages, 55 fuzzy translations, 1055 untranslated messages.
it.po: 97.9129% done - 2674 translated messages, 31 fuzzy translations, 26 untranslated messages.
ko.po: 99.9268% done - 2729 translated messages, 2 untranslated messages.
la.po: 0.183083% done - 5 translated messages, 50 fuzzy translations, 2676 untranslated messages.
lt.po: 2.05053% done - 56 translated messages, 33 fuzzy translations, 2642 untranslated messages.
nb.po: 5.38264% done - 147 translated messages, 98 fuzzy translations, 2486 untranslated messages.
nl.po: 44.0498% done - 1203 translated messages, 276 fuzzy translations, 1252 untranslated messages.
pl.po: 98.1326% done - 2680 translated messages, 29 fuzzy translations, 22 untranslated messages.
pt_BR.po: 97.9861% done - 2676 translated messages, 33 fuzzy translations, 22 untranslated messages.
pt.po: 83.7788% done - 2288 translated messages, 209 fuzzy translations, 234 untranslated messages.
ro.po: 0.32955% done - 9 translated messages, 16 fuzzy translations, 2706 untranslated messages.
ru.po: 93.9216% done - 2565 translated messages, 36 fuzzy translations, 130 untranslated messages.
sk.po: 17.7224% done - 484 translated messages, 15 fuzzy translations, 2232 untranslated messages.
sl.po: 83.9253% done - 2292 translated messages, 201 fuzzy translations, 238 untranslated messages.
uk_UA.po: 90.2966% done - 2466 translated messages, 57 fuzzy translations, 208 untranslated messages.
zh_CN.po: 15.3424% done - 419 translated messages, 194 fuzzy translations, 2118 untranslated messages.
zh_TW.po: 80.6298% done - 2202 translated messages, 260 fuzzy translations, 269 untranslated messages.
```
Statistics for 2.3 as of [11555], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
