# Current Status of Translations
```
cs.po: 11.6313% done - 318 translated messages, 153 fuzzy translations, 2263 untranslated messages.
da.po: 11.7776% done - 322 translated messages, 422 fuzzy translations, 1990 untranslated messages.
de.po: 99.9268% done - 2732 translated messages, 2 fuzzy translations.
en_GB.po: 73.921% done - 2021 translated messages, 415 fuzzy translations, 298 untranslated messages.
es.po: 99.8537% done - 2730 translated messages, 4 fuzzy translations.
et_EE.po: 93.4894% done - 2556 translated messages, 49 fuzzy translations, 129 untranslated messages.
fi.po: 5.7425% done - 157 translated messages, 42 fuzzy translations, 2535 untranslated messages.
fr.po: 86.613% done - 2368 translated messages, 158 fuzzy translations, 208 untranslated messages.
fy.po: 6.18142% done - 169 translated messages, 54 fuzzy translations, 2511 untranslated messages.
ga.po: 2.19459% done - 60 translated messages, 31 fuzzy translations, 2643 untranslated messages.
hr.po: 58.6686% done - 1604 translated messages, 69 fuzzy translations, 1061 untranslated messages.
it.po: 99.9634% done - 2733 translated messages, 1 fuzzy translation.
ko.po: 99.9268% done - 2732 translated messages, 2 fuzzy translations.
la.po: 0.182882% done - 5 translated messages, 48 fuzzy translations, 2681 untranslated messages.
lt.po: 2.04828% done - 56 translated messages, 33 fuzzy translations, 2645 untranslated messages.
nb.po: 5.37674% done - 147 translated messages, 99 fuzzy translations, 2488 untranslated messages.
nl.po: 43.8917% done - 1200 translated messages, 278 fuzzy translations, 1256 untranslated messages.
pl.po: 99.9268% done - 2732 translated messages, 2 fuzzy translations.
pt_BR.po: 99.8537% done - 2730 translated messages, 4 fuzzy translations.
pt.po: 83.2114% done - 2275 translated messages, 220 fuzzy translations, 239 untranslated messages.
ro.po: 54.5721% done - 1492 translated messages, 1 fuzzy translation, 1241 untranslated messages.
ru.po: 93.0871% done - 2545 translated messages, 54 fuzzy translations, 135 untranslated messages.
sk.po: 17.4835% done - 478 translated messages, 20 fuzzy translations, 2236 untranslated messages.
sl.po: 83.3577% done - 2279 translated messages, 212 fuzzy translations, 243 untranslated messages.
tr.po: 99.8537% done - 2730 translated messages, 4 fuzzy translations.
uk_UA.po: 89.5026% done - 2447 translated messages, 74 fuzzy translations, 213 untranslated messages.
zh_CN.po: 15.3255% done - 419 translated messages, 196 fuzzy translations, 2119 untranslated messages.
zh_TW.po: 80.3584% done - 2197 translated messages, 263 fuzzy translations, 274 untranslated messages.
```
Statistics for 2.3, done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
