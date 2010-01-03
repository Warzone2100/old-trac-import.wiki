# Current Status of Translations
```
cs.po: 13.6193% done - 327 translated messages, 112 fuzzy translations, 1962 untranslated messages.
da.po: 13.7859% done - 331 translated messages, 346 fuzzy translations, 1724 untranslated messages.
de.po: 99.9167% done - 2399 translated messages, 1 fuzzy translation, 1 untranslated message.
en_GB.po: 85.506% done - 2053 translated messages, 266 fuzzy translations, 82 untranslated messages.
es.po: 85.631% done - 2056 translated messages, 266 fuzzy translations, 79 untranslated messages.
et_EE.po: 98.9588% done - 2376 translated messages, 16 fuzzy translations, 9 untranslated messages.
fi.po: 7.08038% done - 170 translated messages, 18 fuzzy translations, 2213 untranslated messages.
fr.po: 93.7526% done - 2251 translated messages, 111 fuzzy translations, 39 untranslated messages.
fy.po: 7.53853% done - 181 translated messages, 41 fuzzy translations, 2179 untranslated messages.
ga.po: 2.83215% done - 68 translated messages, 26 fuzzy translations, 2307 untranslated messages.
it.po: 98.9588% done - 2376 translated messages, 15 fuzzy translations, 10 untranslated messages.
la.po: 0.208247% done - 5 translated messages, 36 fuzzy translations, 2360 untranslated messages.
lt.po: 2.66556% done - 64 translated messages, 25 fuzzy translations, 2312 untranslated messages.
nb.po: 6.53894% done - 157 translated messages, 77 fuzzy translations, 2167 untranslated messages.
nl.po: 51.7701% done - 1243 translated messages, 158 fuzzy translations, 1000 untranslated messages.
pl.po: 87.3803% done - 2098 translated messages, 248 fuzzy translations, 55 untranslated messages.
pt_BR.po: 99.0837% done - 2379 translated messages, 13 fuzzy translations, 9 untranslated messages.
pt.po: 97.0845% done - 2331 translated messages, 55 fuzzy translations, 15 untranslated messages.
ro.po: 0.708038% done - 17 translated messages, 15 fuzzy translations, 2369 untranslated messages.
ru.po: 98.9588% done - 2376 translated messages, 16 fuzzy translations, 9 untranslated messages.
sl.po: 97.2095% done - 2334 translated messages, 47 fuzzy translations, 20 untranslated messages.
zh_CN.po: 17.8259% done - 428 translated messages, 130 fuzzy translations, 1843 untranslated messages.
zh_TW.po: 93.0446% done - 2234 translated messages, 109 fuzzy translations, 58 untranslated messages.
```
Statistics for 2.3 as of [8915], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
