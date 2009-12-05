# Current Status of Translations
```
cs.po: 13.6591% done - 327 translated messages, 110 fuzzy translations, 1957 untranslated messages.
da.po: 13.9098% done - 333 translated messages, 344 fuzzy translations, 1717 untranslated messages.
de.po: 99.9165% done - 2392 translated messages, 1 fuzzy translation, 1 untranslated message.
en_GB.po: 85.8396% done - 2055 translated messages, 264 fuzzy translations, 75 untranslated messages.
es.po: 85.9649% done - 2058 translated messages, 264 fuzzy translations, 72 untranslated messages.
et_EE.po: 99.3317% done - 2378 translated messages, 14 fuzzy translations, 2 untranslated messages.
fi.po: 3.80117% done - 91 translated messages, 34 fuzzy translations, 2269 untranslated messages.
fr.po: 94.152% done - 2254 translated messages, 108 fuzzy translations, 32 untranslated messages.
fy.po: 7.56057% done - 181 translated messages, 39 fuzzy translations, 2174 untranslated messages.
ga.po: 2.84043% done - 68 translated messages, 24 fuzzy translations, 2302 untranslated messages.
it.po: 97.5355% done - 2335 translated messages, 46 fuzzy translations, 13 untranslated messages.
la.po: 0.208855% done - 5 translated messages, 36 fuzzy translations, 2353 untranslated messages.
lt.po: 2.67335% done - 64 translated messages, 24 fuzzy translations, 2306 untranslated messages.
nb.po: 6.6416% done - 159 translated messages, 75 fuzzy translations, 2160 untranslated messages.
nl.po: 52.005% done - 1245 translated messages, 156 fuzzy translations, 993 untranslated messages.
pl.po: 87.7193% done - 2100 translated messages, 246 fuzzy translations, 48 untranslated messages.
pt_BR.po: 95.447% done - 2285 translated messages, 79 fuzzy translations, 30 untranslated messages.
pt.po: 97.4937% done - 2334 translated messages, 52 fuzzy translations, 8 untranslated messages.
ro.po: 0.710109% done - 17 translated messages, 14 fuzzy translations, 2363 untranslated messages.
ru.po: 99.3734% done - 2379 translated messages, 13 fuzzy translations, 2 untranslated messages.
sl.po: 97.619% done - 2337 translated messages, 44 fuzzy translations, 13 untranslated messages.
zh_CN.po: 17.9616% done - 430 translated messages, 128 fuzzy translations, 1836 untranslated messages.
zh_TW.po: 93.4002% done - 2236 translated messages, 107 fuzzy translations, 51 untranslated messages.
```
Statistics for 2.2 as of [8615], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
