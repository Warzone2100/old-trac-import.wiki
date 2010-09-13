# Current Status of Translations
```
cs.po: 11.6356% done - 318 translated messages, 153 fuzzy translations, 2262 untranslated messages.
da.po: 11.7819% done - 322 translated messages, 422 fuzzy translations, 1989 untranslated messages.
de.po: 100% done - 2733 translated messages.
en_GB.po: 73.9846% done - 2022 translated messages, 415 fuzzy translations, 296 untranslated messages.
es.po: 97.1826% done - 2656 translated messages, 48 fuzzy translations, 29 untranslated messages.
et_EE.po: 93.5968% done - 2558 translated messages, 48 fuzzy translations, 127 untranslated messages.
fi.po: 5.7446% done - 157 translated messages, 42 fuzzy translations, 2534 untranslated messages.
fr.po: 86.6813% done - 2369 translated messages, 158 fuzzy translations, 206 untranslated messages.
fy.po: 6.18368% done - 169 translated messages, 54 fuzzy translations, 2510 untranslated messages.
ga.po: 2.19539% done - 60 translated messages, 31 fuzzy translations, 2642 untranslated messages.
hr.po: 58.6901% done - 1604 translated messages, 69 fuzzy translations, 1060 untranslated messages.
it.po: 97.2192% done - 2657 translated messages, 47 fuzzy translations, 29 untranslated messages.
ko.po: 99.2682% done - 2713 translated messages, 16 fuzzy translations, 4 untranslated messages.
la.po: 0.182949% done - 5 translated messages, 48 fuzzy translations, 2680 untranslated messages.
lt.po: 2.04903% done - 56 translated messages, 33 fuzzy translations, 2644 untranslated messages.
nb.po: 5.3787% done - 147 translated messages, 99 fuzzy translations, 2487 untranslated messages.
nl.po: 43.9078% done - 1200 translated messages, 278 fuzzy translations, 1255 untranslated messages.
pl.po: 100% done - 2733 translated messages.
pt_BR.po: 100% done - 2733 translated messages.
pt.po: 83.2784% done - 2276 translated messages, 220 fuzzy translations, 237 untranslated messages.
ro.po: 0.329308% done - 9 translated messages, 16 fuzzy translations, 2708 untranslated messages.
ru.po: 93.1943% done - 2547 translated messages, 53 fuzzy translations, 133 untranslated messages.
sk.po: 17.4899% done - 478 translated messages, 20 fuzzy translations, 2235 untranslated messages.
sl.po: 83.4248% done - 2280 translated messages, 212 fuzzy translations, 241 untranslated messages.
uk_UA.po: 89.5719% done - 2448 translated messages, 74 fuzzy translations, 211 untranslated messages.
zh_CN.po: 15.3311% done - 419 translated messages, 196 fuzzy translations, 2118 untranslated messages.
zh_TW.po: 80.4244% done - 2198 translated messages, 263 fuzzy translations, 272 untranslated messages.
```
Statistics for 2.3 as of [11656], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
