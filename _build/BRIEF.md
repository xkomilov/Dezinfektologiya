# Sub-agent uchun ish topshirig'i (topic-docx-packager)

Ildiz: `/projects/sandbox/Dezinfektologiya/_build` (quyida `B`).

## Majburiy o'qish (ishni boshlashdan oldin)
1. `B/skill/SKILL.md` — to'liq (3, 3.1–3.6, 4, 5-bo'limlar qat'iy).
2. `B/skill/references/sources-policy.md`.
3. `B/titles.json` — har mavzuning `sarlavha` maydoni spec'dagi `title` ga **aynan** yoziladi (format `N. Nom`, raqam-nuqta-bo'shliq).

## Rol
Dezinfektolog mutaxassis-o'qituvchi. Matn ilmiy maqola ohangida, shaxsiy ovozsiz (SKILL 3.3).

## Kutubxona (OCR qilingan, matnga aylantirilgan)
- Ro'yxat: `B/kutubxona/royxat.tsv` (id, turi, sana, holat, belgi soni, nomi).
- Matnlar: `B/kutubxona/txt/<id>.txt` (sahifa belgilari `=== sahifa N ===`).
- Qidiruv: `cd B && PYTHONPATH=B/pylib python3 skill/scripts/kutubxona.py qidir --work kutubxona "дезинф|dezinf"`
- Tanlovdan tashqari material: `qidir-sayt "so'z"`, keyin `bitta --work kutubxona <id>`.
- Adabiyotda kutubxona materiali: muallif/tashkilot, nomi, yil (faylda bo'lsa) + `xayrullokomilov.uz/kutubxona, material ID <id>`. Yil faylda bo'lmasa, o'ylab topmang (SKILL 3.3 yil talabi: yil yo'q bo'lsa, boshqa manba tanlang yoki yilni hujjat matnidan aniqlang).

## Asosiy me'yoriy hujjatlar (avval shulardan, SKILL 3.6)
| ID | Hujjat | Holat |
|---|---|---|
| 660 | SanQvaN 0090-25. Dezinfeksiya tadbirlarini o'tkazish ... dezinfeksiya vositalarini saqlash, tashish va ulardan foydalanish (SEOJSQ qo'mitasi qarori 05.05.2025 №8, kuchga kirgan 04.09.2025) | kuchda, ENG ASOSIY |
| 852 | SanPiN 0278-09 (2009). Dezinfeksiya va sterilizatsiya tadbirlarini tashkil etish va nazorat qilish | kutubxonada kuchda deb belgilangan; 0090-25 bilan zid bo'lsa 0090-25 tanlanadi |
| 853 | SanPiN 0280-09. Epidemik o'choqlarda yakuniy va joriy dezinfeksiya | **0090-25 bilan kuchini yo'qotgan** — me'yor manbai sifatida ISHLATILMAYDI |
| 2729 | SanPiN 0342-17. Kasalxona ichi infeksiyalari profilaktikasi (10.01.2017) | kuchda |
| 695 (+692–694) | SanPiN 0292-11. DPM loyihalash | **0020-22 (ID 678) bilan kuchini yo'qotgan** — ishlatilmaydi |
| 678 | SanQvaN 0020-22. DPM loyihalash, qurish va ekspluatatsiya (asosiy matn) | kuchda |
| 743 | SanPiN 0342-17 ning o'zbekcha matni | kuchda |
| 641 | SanQvaN 0020-22 (o'zgartirish). DPM loyihalash, qurish va ekspluatatsiya | kuchda |
| 1652 | OST 42-21-2-85. Tibbiy buyumlarni sterilizatsiya va dezinfeksiya qilish | kuchda (kutubxona bo'yicha) |
| 1655, 1653 | Sterilizatsiyani kimyoviy indikatorlar bilan nazorat qilish | uslubiy |
| 2746 | SSV Buyrug'i №198, 30.04.1997, dezinfeksiya ishini mustahkamlash | kuchda |
| 292 | SSV Buyrug'i №9, 15.01.2024, DPMda sanitariya-epidemiologik tekshiruvlar | kuchda |
| 2095 | MU: kasalxona ichi infeksiyalari epidemiologik nazorati | uslubiy |
| 275, 310 | O'choqli dezinfeksiya bo'limi / Dezinfeksiya bo'limi nizomlari | |
| 395/528, 484, 337, 462 | Vabo (№25 2012), virusli gepatitlar (№542 2018), O'RI (№31 2023, №242 2014) buyruqlari | |
| 2338–2340 | Руководство по эпидемиологии инфекционных болезней (darslik, B daraja) | |
Boshqa mavzular uchun `royxat.tsv` va `qidir` dan foydalaning. Kerak bo'lsa lex.uz va JSST/CDC (WebSearch/WebFetch). DOI faqat tekshirilgan bo'lsa.

## Adabiyotlar soni va xalqaro manbalar (foydalanuvchi qarori, 2026-12-01)
- Adabiyotlar soni qat'iy emas: mavzuga tegishli, haqiqatda ishlatilgan manbalar qancha bo'lsa, shuncha (odatda 4–8). Mavzuga aloqasiz manba to'ldirish uchun qo'shilmaydi.
- Har mavzuda milliy hujjatlardan tashqari mos **JSST (WHO) va/yoki CDC** manbalari qo'shiladi (masalan: CDC Guideline for Disinfection and Sterilization in Healthcare Facilities 2008 (yangilanishlar bilan); WHO Decontamination and Reprocessing of Medical Devices for Health-care Facilities 2016; WHO Guidelines on Hand Hygiene in Health Care 2009; WHO/CDC kasallik bo'yicha fact sheet va qo'llanmalar; CDC Pinkbook; WHO Core components for IPC 2016). Nomi, yili va URL WebSearch/WebFetch orqali tekshiriladi; tekshirilmasa qo'shilmaydi.
- Xalqaro manba milliy me'yorga zid bo'lsa, raqamli me'yor milliy hujjatdan olinadi (SKILL 3.6); xalqaro manba umumiy tamoyil, mexanizm, epidemiologiya uchun ishlatiladi.
- Sohaviy darsliklar (masalan 2338–2340 «Руководство по эпидемиологии инфекционных болезней») yili faylda yoki ishonchli manbada aniqlansa ishlatiladi.
- So'z hisobi: sarlavha va adabiyotlar ro'yxati hisobga kirmaydi (tasdiqlangan).

## Ish tartibi (har bir mavzu)
1. Kutubxonada qidiring (kirill+lotin), me'yoriy hujjatdagi aniq bandni o'qing.
2. `B/specs/NNN.json` yozing (SKILL 4-bo'lim formati): `number`, `title` = titles.json `sarlavha`, 13–15 bo'lim (Kirish 2 abzats, 11–12 asosiy bo'lim × 2 abzats, Xulosa 1 abzats), abzats 45–55 so'z, abzats oxirida `[n]`, qo'sh tirnoq `"` matnda yo'q (faqat «»), `Bu esa` yo'q, «esse» yo'q, manbaga ishora yo'q, birinchi shaxs yo'q.
3. Tasdiqlanmagan faktlar matnga kirmaydi; `B/tasdiqlanmagan/NNN.md` ga yozing (fayl, bo'lim, fakt, sabab).
4. Har mavzu uchun qisqa qayd `B/notes/NNN.md`: ishlatilgan sanitariya hujjati(lari) ID va bandi; hujjat topilmagan bo'lsa shuni yozing; manbalar zidligi va qaysi biri tanlangani (tie-break bo'lsa ko'rsating).
5. Quring: `cd B && NODE_PATH=B/deps/node_modules node skill/scripts/build_docx.js B/specs/NNN.json /projects/sandbox/Dezinfektologiya/natija-oliy --min 800`
   `QISQA` bo'lsa Xulosadan oldin mazmunli bo'lim qo'shib qayta quring. Ogohlantirishlarni tuzating.
6. Partiya oxirida: `python3 B/skill/scripts/check_outputs.py --dir /projects/sandbox/Dezinfektologiya/natija-oliy --min 800` — o'z fayllaringizda XATO qolmasin (boshqa partiyalar fayllariga tegmang).
7. Mavjud `natija-oliy/NNN.docx` va `specs/NNN.json` — faqat o'z partiyangizdagi raqamlar uchun yozasiz; boshqa raqamlarga tegmang.

## Takror/o'xshash savollar
Bir xil savol bo'lsa javob matni bir xil; o'xshash bo'lsa savol kontekstiga qarab. Matnlar qo'lda yoziladi, generator skript ishlatilmaydi.

## Qaytariladigan hisobot (qisqa)
Har fayl: raqam, so'z soni, manbalar soni, ishlatilgan sanitariya hujjati, tasdiqlanmagan faktlar soni. check_outputs natijasi.

## Oldingi partiyalardan kelishilgan qarorlar (izchillik uchun)
- Jurnal shakli: 366/U (2729 dagi «377/U» emas).
- Steril buyum filtrsiz o'ramda saqlash muddati: 2729 bo'yicha 3 sutka (852 dagi 20 sutka filtrli quti uchun; zid bo'lsa 2729 yangisi).
- Fenolftalein/azopiram uchun spirt: 2729 bo'yicha 97%.
- Bronxoskop chayish suvi: 2729 (steril/qaynatilgan/filtrlangan).
- cdc.gov to'g'ridan-to'g'ri 403 berishi mumkin: tools.cdc.gov yoki stacks.cdc.gov nusxasidan o'qing; faqat o'qilgan matndagi faktni yozing.
- Yuqumli kasallik mavzularida (41–149) kasallik bo'yicha amaldagi SSV buyruqlari va SanQvaN ni avval kutubxonadan qidiring (qidir-sayt + bitta): vabo №25 2012 (395/528), gepatitlar №542 2018 (484), O'RI/gripp №31 2023, №242 2014, №224 2023, №236 2023, OITS, sil, bezgak, parazitar kasalliklar, OXYuK. Kasallik bo'yicha JSST fact sheet va CDC sahifalari qo'shiladi.
- cdc.gov/stacks.cdc.gov ko'pincha 403: CDC faktini faqat to'liq o'qilgan matndan yozing (tools.cdc.gov nusxasi yoki boshqa rasmiy ko'zgu); faqat qidiruv parchasiga tayanib raqam yozmang. CDC o'qilmasa, JSST manbasi yetarli.
- 41–80 dagi tanlovlar (keyingi mavzularda shu qiymatlar ishlatiladi; tegishli specs/NNN.json ni oching): o'tkir ichak infeksiyalari — SSV №122 (25.03.2015, ID 436); parazitar — SSV №121 ilovalari (1520, 1522, 1523, 1525); vabo yakuniy dezinfeksiyasi 24 soat (660); emlash kalendari — ID 814; gepatitlar — №542 (484), VGA yashirin davri 7–50 kun, VGE 15–60 kun; sil — №383 (475); OXYuK/zoonozlar — №37 (536), SanQvaN 0039-22 (777); salmonellyoz yashirin davri 436 bo'yicha (078 ga qarang).
- Takror mazmun: bir kasallik ikki mavzuda (masalan «...yuqish mexanizmi bo'yicha epidemik qarshi chora tadbirlar» va «...etiologiyasi, epidemiologiyasi va profilaktikasi») uchrasa, raqamlar (inkubatsiya, kuzatuv muddati, dispanser muddati) bir xil bo'lishi kerak: oldin yozilgan specs/NNN.json ni tekshiring.
