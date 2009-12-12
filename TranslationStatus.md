# Current Status of Translations
```
cs.po: 13.6421% done - 327 translated messages, 111 fuzzy translations, 1959 untranslated messages.
da.po: 13.8924% done - 333 translated messages, 345 fuzzy translations, 1719 untranslated messages.
de.po: 100% done - 2397 translated messages.
en_GB.po: 85.7322% done - 2055 translated messages, 265 fuzzy translations, 77 untranslated messages.
es.po: 85.8573% done - 2058 translated messages, 265 fuzzy translations, 74 untranslated messages.
et_EE.po: 99.2073% done - 2378 translated messages, 15 fuzzy translations, 4 untranslated messages.
fi.po: 3.79641% done - 91 translated messages, 35 fuzzy translations, 2271 untranslated messages.
fr.po: 94.0342% done - 2254 translated messages, 109 fuzzy translations, 34 untranslated messages.
fy.po: 7.55111% done - 181 translated messages, 40 fuzzy translations, 2176 untranslated messages.
ga.po: 2.83688% done - 68 translated messages, 25 fuzzy translations, 2304 untranslated messages.
it.po: 99.2073% done - 2378 translated messages, 14 fuzzy translations, 5 untranslated messages.
la.po: 0.208594% done - 5 translated messages, 36 fuzzy translations, 2356 untranslated messages.
lt.po: 2.67% done - 64 translated messages, 24 fuzzy translations, 2309 untranslated messages.
nb.po: 6.63329% done - 159 translated messages, 76 fuzzy translations, 2162 untranslated messages.
nl.po: 51.9399% done - 1245 translated messages, 157 fuzzy translations, 995 untranslated messages.
pl.po: 87.6095% done - 2100 translated messages, 247 fuzzy translations, 50 untranslated messages.
pt_BR.po: 95.3275% done - 2285 translated messages, 80 fuzzy translations, 32 untranslated messages.
pt.po: 97.3717% done - 2334 translated messages, 53 fuzzy translations, 10 untranslated messages.
ro.po: 0.70922% done - 17 translated messages, 14 fuzzy translations, 2366 untranslated messages.
ru.po: 99.2491% done - 2379 translated messages, 14 fuzzy translations, 4 untranslated messages.
sl.po: 97.4969% done - 2337 translated messages, 45 fuzzy translations, 15 untranslated messages.
zh_CN.po: 17.9391% done - 430 translated messages, 129 fuzzy translations, 1838 untranslated messages.
zh_TW.po: 93.2833% done - 2236 translated messages, 108 fuzzy translations, 53 untranslated messages.
```
Statistics for 2.3 as of [8662], done by running the following in po/:
```
for i in *.po; do echo -n $i:\ ; msgfmt --statistics $i 2>&1 | awk 'ORS="% done - " {print 100*$1/($1+$4+$7)}'; msgfmt --statistics $i; done
```
