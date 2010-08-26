# Current Status of Translations
```
cs.po: 11.6526% done - 318 translated messages, 154 fuzzy translations, 2257 untranslated messages.
da.po: 11.7992% done - 322 translated messages, 425 fuzzy translations, 1982 untranslated messages.
de.po: 100% done - 2729 translated messages.
en_GB.po: 74.1664% done - 2024 translated messages, 414 fuzzy translations, 291 untranslated messages.
es.po: 97.9846% done - 2674 translated messages, 31 fuzzy translations, 24 untranslated messages.
et_EE.po: 94.3936% done - 2576 translated messages, 31 fuzzy translations, 122 untranslated messages.
fi.po: 5.75302% done - 157 translated messages, 42 fuzzy translations, 2530 untranslated messages.
fr.po: 87.3214% done - 2383 translated messages, 145 fuzzy translations, 201 untranslated messages.
fy.po: 6.19274% done - 169 translated messages, 54 fuzzy translations, 2506 untranslated messages.
ga.po: 2.19861% done - 60 translated messages, 31 fuzzy translations, 2638 untranslated messages.
hr.po: 59.399% done - 1621 translated messages, 55 fuzzy translations, 1053 untranslated messages.
it.po: 97.9846% done - 2674 translated messages, 31 fuzzy translations, 24 untranslated messages.
ko.po: 88.494% done - 2415 translated messages, 34 fuzzy translations, 280 untranslated messages.
la.po: 0.183217% done - 5 translated messages, 50 fuzzy translations, 2674 untranslated messages.
lt.po: 2.05203% done - 56 translated messages, 33 fuzzy translations, 2640 untranslated messages.
nb.po: 5.38659% done - 147 translated messages, 98 fuzzy translations, 2484 untranslated messages.
nl.po: 44.0821% done - 1203 translated messages, 276 fuzzy translations, 1250 untranslated messages.
pl.po: 98.2045% done - 2680 translated messages, 29 fuzzy translations, 20 untranslated messages.
pt_BR.po: 98.0579% done - 2676 translated messages, 33 fuzzy translations, 20 untranslated messages.
pt.po: 83.8402% done - 2288 translated messages, 209 fuzzy translations, 232 untranslated messages.
ro.po: 0.329791% done - 9 translated messages, 16 fuzzy translations, 2704 untranslated messages.
ru.po: 93.9905% done - 2565 translated messages, 36 fuzzy translations, 128 untranslated messages.
sk.po: 17.7354% done - 484 translated messages, 15 fuzzy translations, 2230 untranslated messages.
sl.po: 83.9868% done - 2292 translated messages, 201 fuzzy translations, 236 untranslated messages.
uk_UA.po: 90.3628% done - 2466 translated messages, 57 fuzzy translations, 206 untranslated messages.
zh_CN.po: 15.3536% done - 419 translated messages, 194 fuzzy translations, 2116 untranslated messages.
zh_TW.po: 80.6889% done - 2202 translated messages, 260 fuzzy translations, 267 untranslated messages.
```
Statistics for 2.3 as of [11541], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
