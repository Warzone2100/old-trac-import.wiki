# Current Status of Translations
```
cs.po: 11.6484% done - 318 translated messages, 153 fuzzy translations, 2259 untranslated messages.
da.po: 11.7949% done - 322 translated messages, 422 fuzzy translations, 1986 untranslated messages.
de.po: 100% done - 2730 translated messages.
en_GB.po: 74.0659% done - 2022 translated messages, 414 fuzzy translations, 294 untranslated messages.
es.po: 97.2894% done - 2656 translated messages, 47 fuzzy translations, 27 untranslated messages.
et_EE.po: 93.6996% done - 2558 translated messages, 47 fuzzy translations, 125 untranslated messages.
fi.po: 5.75092% done - 157 translated messages, 42 fuzzy translations, 2531 untranslated messages.
fr.po: 86.7766% done - 2369 translated messages, 157 fuzzy translations, 204 untranslated messages.
fy.po: 6.19048% done - 169 translated messages, 54 fuzzy translations, 2507 untranslated messages.
ga.po: 2.1978% done - 60 translated messages, 31 fuzzy translations, 2639 untranslated messages.
hr.po: 58.7546% done - 1604 translated messages, 68 fuzzy translations, 1058 untranslated messages.
it.po: 97.326% done - 2657 translated messages, 46 fuzzy translations, 27 untranslated messages.
ko.po: 99.3773% done - 2713 translated messages, 15 fuzzy translations, 2 untranslated messages.
la.po: 0.18315% done - 5 translated messages, 48 fuzzy translations, 2677 untranslated messages.
lt.po: 2.05128% done - 56 translated messages, 33 fuzzy translations, 2641 untranslated messages.
nb.po: 5.38462% done - 147 translated messages, 99 fuzzy translations, 2484 untranslated messages.
nl.po: 43.956% done - 1200 translated messages, 277 fuzzy translations, 1253 untranslated messages.
pl.po: 100% done - 2730 translated messages.
pt_BR.po: 97.4359% done - 2660 translated messages, 47 fuzzy translations, 23 untranslated messages.
pt.po: 83.37% done - 2276 translated messages, 219 fuzzy translations, 235 untranslated messages.
ro.po: 0.32967% done - 9 translated messages, 16 fuzzy translations, 2705 untranslated messages.
ru.po: 93.2967% done - 2547 translated messages, 52 fuzzy translations, 131 untranslated messages.
sk.po: 17.5092% done - 478 translated messages, 19 fuzzy translations, 2233 untranslated messages.
sl.po: 83.5165% done - 2280 translated messages, 211 fuzzy translations, 239 untranslated messages.
uk_UA.po: 89.6703% done - 2448 translated messages, 73 fuzzy translations, 209 untranslated messages.
zh_CN.po: 15.348% done - 419 translated messages, 196 fuzzy translations, 2115 untranslated messages.
zh_TW.po: 80.5128% done - 2198 translated messages, 262 fuzzy translations, 270 untranslated messages.
```
Statistics for 2.3 as of [11632], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
