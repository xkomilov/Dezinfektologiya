# O'zgarishlar jurnali (topic-docx-packager)

Qoida: sessiya davomida foydalanuvchi kiritgan har bir o'zgartirish (matn, tartib, manba, format, papka, hajm qoidasi va h.k.) shu yerga sana bilan yoziladi. Skill qoidasiga ta'sir qilsa, SKILL.md ham yangilanadi.

## 2026-11-08 — Skill yaratildi

- Asos: foydalanuvchi prompt fayli `D:\PROMPT\Röyxat böyiça paketli mavzular tayyorlaş.docx` (Epidemiolog/virusolog/immunolog/parazitolog uchun mavzu paketlari).
- Universal qilindi: manba, natija papkasi, soha/rol va qo'shimcha kutubxona papkasi seans boshida so'raladi.
- Hajm qoidasi: sarlavha va "Foydalanilgan adabiyotlar" hajmga kirmaydi; bo'lim sarlavhalari kiradi. Bu prompt tomonidan "tasdiqlash kerak bo'lgan taxmin" deb belgilangan — birinchi partiyada foydalanuvchi tasdiqlashi kerak.
- Partiya ish tartibi: 8–10 mavzu/partiya; birinchi partiya tasdiqlangach qolgani mustaqil bajariladi.

## Ochiq savollar (tasdiqlanishi kerak)

- So'z hisobi qoidasi (yuqoridagi taxmin).
- Kutubxona papkasi (`D:\KUTUBXONA`) — faqat shu prompt uchun berilgan; universal skillda seans boshida so'raladi.

## 2026-11-08 — Seans: 1-partiya (001–010) tayyorlandi

- Manba: `D:\TEST\Эпидемиология\Эпидемиология шифокор ёрдамчиси\2-тоифа\Epidemiolog vrach yordamchilari uchun 2-тоифа.docx` (153 qator; 1–2 qatorlar sarlavha, shuning uchun 151 mavzu deb olindi — tasdiqlash kerak).
- Natija: `D:\TEST\Эпидемиология\Эпидемиология шифокор ёрдамчиси\2-тоифа\Мавзу`.
- Soha: epidemiolog vrach yordamchisi (prompt matnidan).
- Kutubxona: `D:\KUTUBXONA` (975 fayl) — 001–010 uchun o'qilgan manbalar: Umirov 2012 (1-bob, adabiyotlar), Mirtazaev 2016 (8-bob, yuqish mexanizmi), KPI hujjati (ҳудудий бўлим), Zornikov 2016, «ЭМЛАШ КАЛЕНДАРИ».
- Kutubxona + veb manbalar: Plotkin 2010 (DOI 10.1128/CVI.00131-10) va WHO «Immunization in Practice» 2015 (ISBN 978-92-4-154909-7) veb orqali tekshirildi.
- Ma'lum kamchilik: ko'p umumiy faktlar [1]/[2] manbalariga bog'langan, lekin matnning har bir jumlasi sahifa bo'yicha tekshirilmagan.

## 2026-11-08 — Seans o'zgarishi: sarlavha formati

- Foydalanuvchi so'rovi: sarlavha "1-mavzu. ..." emas, "1. [Mavzu nomi]" ko'rinishida bo'lsin.
- Amal: barcha spec sarlavhalari shu formatga o'tkazildi (`N. Mavzu nomi`). Builder o'zgarmadi, sarlavha spec'dan olinadi.
- Qoida: keyingi yangi spec'larda sarlavha `"N. Mavzu nomi"` ko'rinishida yoziladi.
- Holat: mavzular soni 151 (tasdiqlangan). 1–20 tayyor; 21–30 hali minimumga yetmagan; 31–151 boshlanmagan.

## 2026-11-08 — Yakuniy holat: 151 ta mavzu

- Natija papkasi: `D:\TEST\Эпидемиология\Эпидемиология шифокор ёрдамчиси\2-тоифа\Мавзу` — 151 ta fayl (001.docx … 151.docx).
- Spec manbasi: `...\2-тоифа\_build\specs\` (151 ta JSON). Builder: `--min 800`, barcha fayllar OK. Mustaqil tekshiruv (check_outputs.ps1): XATO yo'q.
- Sarlavhalar: `N. Mavzu nomi` formati (nol bilan boshlanmaydi; 041, 081, 101 kabi nomlar normalizatsiya qilindi).
- Parallel agentlar 13 ta guruh bo'yicha yozdi (G01–G13). Har bir guruh o'z tekshiruvini bajardi.
- Ochiq masalalar (fayllar bo'yicha [tasdiqlanmagan] belgilari bor):
  - 057 (botulizm), 139 (oqsim atamasi), 148–149 (qoqshol klinikasi), 135–136, 138: manbada ma'lumot yetarli emas.
  - Sterilizatsiya/dezinfeksiya raqamlari (111, 114, 115, 118 va 1655/1656 PDF) OCR matnidan; asl nusxa bilan tekshirish kerak.
  - Manbalar o'rtasidagi ziddiyatlar: 134 (KQT endemikligi), 127 (Qrim isitmasi), 108 (faol xlor 66%/35%), 109–110 (spirt 95%/97%), 096 (kamera rejimi).
  - Mirtazaev darsligi bob darajasida havola qilingan; sahifalar tekshirilmagan.
- Qolgan holat: yo'q. Barcha 151 mavzu tayyor.

## 2026-11-09 — Yangi seans: Parazitologiya manbasi (121 savol)

- Manba: `D:\TEST\Паразитолог лаборант\Шифокор\Паразитолог-лаборант шифокор  олий тоифа врач\Parazitar kasalliklar laboratoriya diagnostikasi mutaxassisligi oliy-toifa.docx`. Natija: `...\Мавзу`. Kutubxona: `D:\KUTUBXONA` (791 PDF).
- Rol o'zgartirildi: avval "epidemiolog" deb yozilgan edi, foydalanuvchi so'rovi bilan "Parazitologiya bo'yicha oliy toifali shifokor" qilindi.
- Sarlavha qoidasi: mavzu sarlavhasi — manbadagi savol matni, raqam 1–121, format `N. <savol>`. Ba'zi savollarda imlo tuzatildi (003, 004, 005, 010 sarlavhalari).
- Takrorlar joyida qoldirildi (23 ta aniq takror). Bir xil mavzuga bir xil asosiy javob; javob aniq mavzu doirasida yoziladi.
- Partiya 1 (001–010) yozildi, 800 so'z minimumi bilan OK. So'z hisobi qoidasi (sarlavha va adabiyot hisobga kirmaydi) hali tasdiqlanmagan.
- Muammo: D:\KUTUBXONA dagi kirill PDF'larning matn qatlami buzuq (pdftotext harflarni yo'qotadi); poppler (pdftoppm) yo'q, shuning uchun sahifalarni ko'rib o'qib bo'lmadi. Ochiq o'qilganlar: Vikipediya «Bezgak» (lotin), «Безгакни даволаш протоколи» (qisman). Partiya 1 faktlari asosan umumiy parazitologik bilimga va CDC/JSST qidiruv natijalariga tayanadi, shu sabab ko'p manbalar [tasdiqlanmagan] deb belgilangan.
- Hal qilinmagan: kirill PDF'larni o'qish uchun poppler o'rnatish yoki OCR. Foydalanuvchi qaror beradi.

## 2026-11-09 — Tasdiqlangan: 1-partiya; 11–121 uchun qoidalar

- Foydalanuvchi tasdiqladi: 001–010 va so'z hisobi (sarlavha va adabiyot hisobga kirmaydi, minimum 800).
- Takrorlar: 121 ta fayl, takrorlar joyida. Bir xil mavzuga bir xil javob: matn kalitlar bo'yicha (`_build\keys\<KEY>.json`) yoziladi, `_build\gen.js` raqam va savol sarlavhasini qo'yib 11–121 specs yaratadi.
- Mavzu kalitlari: masalan ENT_tape (n=11,12), L_joy (4,13,107), M_yuqish (9,30,50,80,85,101,112), M_chivin (38,61,90) va boshqalar. Ba'zi o'xshash savollar (masalan "Bezgak nimaning chaqishidan..." va "Bezgak qanday yuqadi") bitta mavzu deb qabul qilindi.
- Holat: 22 ta fayl 800+ so'z bilan yozildi (001–010, 013, 023, 030, 050, 080, 085, 087, 099, 101, 107, 112, 116). Qolgan ~99 ta spec hali 800 so'zga yetmagan (ko'pi 170–600 so'z). Kengaytirish davom etmoqda.
- Muammo: kirill kutubxona PDF'lari o'qilmaydi (poppler yo'q). Matnlar umumiy bilim va CDC/JSST qidiruv natijalariga tayanadi; ko'p manbalar [tasdiqlanmagan].
- Eslatma: mavzu 1-121 uchun savol sarlavhalarida ba'zi imlo tuzatildi.

## 2026-11-09 — 121 ta fayl tayyor (ichki kalitlar orqali)

- Foydalanuvchi qarori: kirill kutubxona PDF'lar o'qilmaydi, shu sabab xalqaro manbalar veb-qidiruv orqali qidirildi (WHO, CDC DPDx/Yellow Book, PAHO, PMC). Qo'shimcha OCR qilinmadi.
- Usul: takrorlar bitta mavzu kalitiga (`_build\keys\<KEY>.json`) bog'landi, `_build\gen.js` 11–121 specs ni yaratadi; 1–10 alohida yozilgan.
- Natija: `Мавзу` papkasida 121 ta NNN.docx, har biri 800+ so'z (`check_outputs.ps1 -Min 800 -Expected 121`: XATO yo'q).
- Ma'lum kamchiliklar: matnlar umumiy parazitologik bilimga asoslangan, ko'pi manba ko'rsatilgan lekin to'liq o'qilmagan; ayrim faktlar [tasdiqlanmagan]; ko'p bo'limlar bir-biriga o'xshash (takror tuzilma); dozalar va aniq muddatlar milliy protokol tasdig'isiz berilmagan. Ekspert tekshiruvi kerak.

## 2026-11-09 — Yangi seans: 1-toifa manbasi (118 savol), qayta yozish

- Manba: `D:\TEST\Паразитолог лаборант\Шифокор\Паразитолог-лаборант шифокор  1-тоифа врач\Parazitar kasalliklar laboratoriya diagnostikasi mutaxassisligi 1-toifa.docx` (121 qator: 3 ta sarlavha + 118 savol). Natija: `...\1-тоифа врач\Мавзу`. Rol: Parazitologiya bo'yicha oliy toifali shifokor.
- Raqamlash: fayl NNN = manba savoli (qator NNN+3). Sarlavha: `N. <savol matni>`.
- Eski holat: `Мавзу` papkasidagi 118 ta fayl tekshiruvdan o'tmadi (adabiyot bo'limi yo'q, 60+ tasi 800 so'zdan kam, apostroflar noto'g'ri). Foydalanuvchi papkani tozaladi; eski fayllar qayta yozildi.
- Qaror (foydalanuvchi, 2026-11-09): 118 ta alohida fayl. Bir xil savol — bir xil javob; o'xshash savol — kontekstdan kelib chiqib javob. Hammasi qo'lda yoziladi: `_build\keys` va `gen.js` usuli bu seansda ishlatilmaydi. Qoida SKILL.md 3-bandiga kiritildi.
- Takroriy/o'xshash savollar (manba qatori -> fayl): [17], [43], [79] ho'kiz tasmasi oxirgi xo'jayini -> 014, 040, 076; [60]/[61] askaridoz klinikasi -> 057, 058; [101], [104], [112], [115] lambliya sistalari materiali -> 098, 101, 109, 112; [66]/[113] qilbosh oxirgi xo'jayini -> 063, 110; [9]/[33] chivin nazorati -> 006, 030; [59]/[90] appenditsitga o'xshash gelmintoz -> 056, 087; [89]/[93] tez-tez uchraydigan dastlabki belgilar -> 086, 090; [84] -> 081.
- Muhit cheklovi: `D:\KUTUBXONA` dagi kirill PDF'larni o'qib bo'lmadi (`pdftoppm` yo'q, Python yo'q, Read PDF render qila olmadi). 121-buyruq ilovalari faqat fayl nomi bo'yicha havola qilinadi; matn faktlari [tasdiqlanmagan].
- Tekshirilgan manbalar (veb, 2026-11-09): WHO malaria guidelines (yangilanish 13.08.2025); Garcia 6th ed. (ASM Press, 2016); WHO TRS 949 (2010); WHO STH guideline (2017); Manson 23rd ed. (Elsevier, 2014); CDC DPDx.
- Holat (2026-11-09, seans oxiri): `_build\specs` da 001–028 spec yozildi. 001–023 builder bo'yicha OK (800+ so'z). 024–028 ham OK (800+). 029 va 031 hali 800 dan kam (500–540 so'z). 030, 032–118 hali yozilmagan. Mavzu papkasida hozircha 28 ta fayl (001–028).
- Holat (davomi): 001–038 va nusxa savollar (030, 032, 040, 054, 077, 088, 091, 092, 096, 098, 101, 112) yozildi, builder bo'yicha OK. Qolgan savollar: 039, 041–053, 055–057, 058(=057), 059–073, 074(=053), 075, 076(=014), 078, 079(=072), 080(=048), 081–086, 087(=056), 089, 090(=086), 093–095, 097, 099, 100, 102–111 (110=063, 111=048), 113–118.
- Holat (yangilangan): 001–047 (copy: 030, 032, 040, 054, 077, 088, 091, 092, 096, 098, 101, 112) builder bo'yicha OK. Qolgan: 048–053, 055–057, 058(=057), 059–073, 074(=053), 075, 076(=014), 078, 079(=072), 080(=048), 081–086, 087(=056), 089, 090(=086), 093–095, 097, 099, 100, 102–109, 110(=063), 111(=048), 113–118.
- Holat (2026-11-09, so'nggi): 001–051 va nusxalar (030, 032, 040, 054, 076, 077, 080, 088, 091, 092, 096, 098, 101, 111, 112) builder bo'yicha OK. 052 spec yozilgan, lekin 515 so'z (kam). Qolgan: 053, 055–057, 058(=057), 059–073, 074(=053), 075, 078, 079(=072), 081–086, 087(=056), 089, 090(=086), 093–095, 097, 099, 100, 102–109, 110(=063), 113–118.
- Muhim: yangi fayl uchun ~25 so'zli paragraflar kam so'z beradi; har bir fayl uchun 800 ga yetish odatda 10–15 ta qo'shimcha tahrir talab qiladi. Tezroq yo'l: minimumni ko'rib chiqish (foydalanuvchi qarori kerak).
- Ish usuli: asl savol yozilgandan keyin Edit bilan 1–3 bo'lim qo'shiladi, so'ng builder. Har bir fayl ~6–10 chaqiruv talab qiladi.
- Muhim saboq: qisqa paragraflar so'z hisobini kam ko'rsatadi; har bir faylga kamida 16–20 paragraf (har biri 40+ so'z) yozish kerak, aks holda builder "QISQA" beradi. Yozuv yo'nalishi: `build_docx.js` qayta ishga tushiriladi, keyin `check_outputs.ps1`.
- Takroriy savollar uchun nusxa: 030 = 006, 040 = 014, 058 = 057, 063 = 110, 054 = 023, 074 = 053, 076 = 014, 077 = 021, 087 = 056, 088 = 013, 090 = 086, 091 = 027, 092 = 008, 096 = 021, 098/101/109/112/020 — bir xil javob (sistalar materiali), 111 = 048, 114 ≈ 102 (qalin tomchi), 118 ≈ 020... (to'liq ro'yxat ishda tekshiriladi).

## 2026-11-09 — Yakuniy holat: 118 ta fayl, 800+ so'z

- Barcha 118 spec yozildi (`_build\specs\001.json`–`118.json`); nusxalar: 030, 032, 040, 054, 074, 076, 077, 079, 080, 087, 088, 090, 091, 092, 096, 098, 101, 110, 111, 112. `build_docx.js`: 118 OK, muammo 0. `check_outputs.ps1 -Min 800 -Expected 118`: XATO yo'q.
- Sarlavhalar manba savol matniga moslashtirildi (094, 095, 100, 102, 103, 105–109, 113–118); 117 dagi "qoydalanamiz" imlosi "foydalanamiz" qilib tuzatildi.
- Ochiq / tasdiqlanmagan: 114 (BM-SOM-№05), 118 (BM-SOM-№09) va 115 (metodik qo'llanma nomi) hujjatlarining matni o'qilmagan — umumiy xalqaro usul bayon qilingan, hujjatga havola [tasdiqlanmagan] deb belgilangan. 117 dagi 121-buyruq ilovasi ham o'qilmagan.
- 089 savolining ma'nosi noaniq ("o'z doirasini tark etmaydi"); P. falciparum javob qilib berildi, gipnozoit farqi [tasdiqlanmagan].
- Dozalar (mebendazol, albendazol, pirantel, primaxin, praziquantel) xalqaro manbalarga tayanadi; milliy protokol bilan tasdiqlanmagan — ishlatishdan oldin tekshiriladi.
- Saboq: spec'ni 800 ga yetkazish uchun odatda paragraflar sonini ~1.5–2 barobar oshirish kerak. Yangi spec'lar 12–16 bo'lim, har bir bo'lim 2 paragraf, har bir paragraf 40+ so'z qilib yozilsa, birinchi qurishda OK chiqadi.

## 2026-11-09/10 — Seans: 2-toifa esse paketi (120 savol)

- Manba: `D:\TEST\Паразитолог лаборант\Шифокор\Паразитолог-лаборант шифокор  2-тоифа врач\` savollar docx (120 savol) va foydalanuvchining og'zaki javoblar hujjati (`_build\doc_answers\NNN.txt`). Natija: `...\2-тоифа врач\Мавзу_esse`. Spec: `_build\specs_essay`. Rol: Parazitologiya bo'yicha oliy toifali shifokor.
- Foydalanuvchi uslub qoidalari (5 band): 1) bitta savol = bitta esse: sarlavha-savol, Kirish, 5–8+ nomlangan bo'lim, Xulosa, adabiyotlar; 2) havolalar faqat faktlarda, paragraf oxirida birlashtirilib; 3) raqamlangan adabiyotlar ro'yxati: manba nomi, URL, «Tekshiruv holati»; 4) kamida 800 so'z (builder hisobi); 5) istalgan manba mumkin, tekshirilmagani holati bilan belgilanadi.
- Qo'shimcha qaror: tekshirilmagan manbani tekshirilgan deb ko'rsatmaslik; asos — foydalanuvchi hujjati, tekshirilgan manbalar bilan birga; jumlalar takrorlanmaydi; bir xil savol → bir xil esse (nusxa), o'xshash savol → kontekstga mos.
- Nusxalar: 006=067, 008=076, 026=071, 031=065, 032=051, 035=069=073, 048=068, 060=077, 081=100, 087=116, 098=115, 103=111, 001=042, 083=090.
- Yordamchi skriptlar (`_build\tools`): prune_refs.js, add_section.js, copy_spec.js, check_cites.js (ul/ol ichini ham tekshiradi).
- Yakun (2026-11-10): 120 ta NNN.docx; `check_outputs.ps1 -Min 800 -Expected 120` — XATO yo'q; so'z soni 800–1080.
- 2026-11-10 (foydalanuvchi): `Мавзу_esse` sarlavhalari ikki xil raqamlangan edi («001.» va «5.»). Hammasi «1.»–«120.» ko'rinishiga keltirildi (raqam oldidagi nollar olib tashlandi); fayl nomlari NNN.docx bo'lib qoldi. Qoida: sarlavhada raqam nolsiz yoziladi.

## 2026-11-11 — Seans: Laborant (oliy toifa), 148 mavzu, esse uslubida qayta yozish

- Manba: `D:\TEST\Паразитолог лаборант\Лаборант-янги\олий тоифа лаборант-янги\Мавзу1` (148 ta mavzu docx; har biri 301–867 so'z, adabiyotlar bilan). Natija: `...\Мавзу`. Kutubxona: `D:\KUTUBXONA` (975 fayl). Rol: Parazitologiya bo'yicha oliy toifali shifokor. Ish papkasi: `...\олий тоифа лаборант-янги\_build` (specs, src_txt, session.json).
- Foydalanuvchi qarori: mavjud `Мавзу1` matnlari asos qilib olinadi, esse uslubida kengaytirib qayta yoziladi (faktlar va tekshirilgan havolalar saqlanadi); kamida 800 so'z.
- Foydalanuvchi qarori (SKILL.md 3-band o'zgardi): havolalar har bir fakt yonida emas, **abzats oxirida** beriladi, masalan `... [1, 3].`
- Sarlavha: `N. Mavzu nomi` (nolsiz, birinchi harf katta, qolgani kichik).
- Skriptlar: `build_docx.js` va `check_outputs.ps1` endi `[1, 2]` va `[1–3]` ko'rinishidagi birlashgan havolalarni taniydi (avval faqat `[1]` tanilar edi, shuning uchun soxta "ishlatilmagan manba" ogohlantirishi chiqardi).
- Foydalanuvchi so'rovi: muloqot o'zbek tilida; ruxsat so'ralganda buyruq maqsadi o'zbekcha yoziladi; ish avtomatik (to'xtovsiz) bajariladi.
- Holat (2026-11-11): 1-partiya (001–010) `Мавзу` ga yozildi; builder va `check_outputs.ps1 -Min 800 -Expected 10`: XATO yo'q (801–841 so'z, 6–15 manba). Faktlar `Мавзу1` matnlaridan olindi, yangi faktlar qo'shilmadi (qo'shilganlari umumiy parazitologik bilim, mavjud manbalarga bog'landi). Foydalanuvchi qarori: tayyor fayllar darhol `Мавзу` ga yoziladi. Saboq: esse uchun 9–11 bo'lim, har biri 2 paragraf (60–90 so'z) yozilsa birinchi qurishda 800+ chiqadi.
- 2026-11-11 (foydalanuvchi tasdig'i): so'z hisobiga sarlavha va adabiyotlar ro'yxati kirmaydi, minimum 800 so'z. Holat: 001–020 `Мавзу` ga yozildi, `check_outputs.ps1 -Min 800 -Expected 20` XATO yo'q (800–866 so'z).
- Texnik saboq: bir turda ko'p `str_replace` qilib, tur uzilsa, tahrirlar yo'qolishi mumkin. Har partiyada tahrirdan keyin shu turning o'zida qurish va natijani tekshirish kerak. `permissions.yaml` (IDE 1.x) foydalanuvchi tomonidan yaratildi: `node *` va `powershell -ExecutionPolicy Bypass -File *` so'rovsiz ishlaydi.
- Holat (2026-11-11): 001–040 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 40` XATO yo'q (800–868 so'z). Saboq: 10 bo'lim x 2 abzats yetmaydi (~700–750 so'z chiqadi); birinchi yozishdayoq 12–13 bo'lim, har abzats 70+ so'z yozish kerak.
- Holat (2026-11-11): 001–050 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 50` XATO yo'q (800–905 so'z). Qoldi: 051–148 (98 ta). Saboq: bir bo'lim 2 abzats ≈ 70 so'z; 800 so'zga yetish uchun kamida 14 bo'lim (yoki 3 abzatsli bo'limlar) kerak.
- Holat (2026-11-11): 001–060 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 60` XATO yo'q (800–905 so'z). Qoldi: 061–148 (88 ta). 051–060 faktlari `Мавзу1` matnlaridan olindi; 057–058 O'zbekiston ma'lumotlari Kovalenko 2011 (Parasites & Vectors) va Kovalenko 2011 (Med. Parazitol.) maqolalaridan.
- Holat (2026-11-11): 001–070 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 70` XATO yo'q (800–921 so'z). Qoldi: 071–148 (78 ta). 061–070 (leyshmanioz davolash va KQT) faktlari `Мавзу1` matnlaridan olindi; KQT mavzularida milliy hujjat va akaritsid ro'yxati tasdiqlanmagan deb belgilangan (064, 066, 069).
- Holat (2026-11-11): 001–110 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 100` XATO yo'q (100 gacha tekshirildi). Qoldi: 111–148. 071–110 faktlari `Мавзу1` matnlaridan olindi; qo'shilgan umumiy bo'limlar (laboratoriya xodimi roli, differensial tashxis va h.k.) manba bilan jumlama-jum solishtirilmagan. Tasdiqlanmagan-ma'lumot bo'limlari: 092, 093, 094 (Rossiya uslubiy ko'rsatmalari O'zbekistonga mosligi), 101 (veterinariya me'yorlari va muzlatish rejimi).
- Holat (2026-11-11): 001–148 `Мавзу` ga yozildi; `check_outputs.ps1 -Min 800 -Expected 148` XATO yo'q (800–1062 so'z, o'rtacha 847). Loyiha yakunlandi. 111–148 faktlari `Мавзу1` matnlaridan olindi. Tasdiqlanmagan-ma'lumot bo'limlari (Rossiya hujjatlari/milliy me'yor tekshirilmagan): 092, 093, 094, 101, 118, 121, 128, 131, 137, 138, 141, 142, 143, 146 (oldingilar: 008, 022, 048, 050, 064, 066, 069, 073, 074, 079). Saboq: 13–15 bo'lim (har biri 2 abzats, 45–55 so'z) birinchi qurishda 800+ beradi; 12 bo'limda 780–795 chiqadi.
- 2026-11-11: foydalanuvchi talabi bilan esse uslubida yozish tartibi SKILL.md ga kiritildi (3-bandda ishora va yangi 3.1-bo'lim: tuzilma, abzats hajmi, 13+ bo'lim qoidasi, abzats oxiridagi havola, manba bilan ishlash, ishlash tartibi).
- 2026-11-11: SKILL.md dagi skript yo'llari `D:\TEST\.claude\skills\...` dan haqiqiy joy `C:\Users\xkomilov\.claude\skills\...` ga almashtirildi (3 joy: read_source.ps1, build_docx.js, check_outputs.ps1).

## 2026-11-13 — Sayt kutubxonasi skillga kiritildi

- Foydalanuvchi so'rovi: sayt kutubxonasiga kirish va PDF o'qish yo'lini skillga kiritish.
- Qo'shildi: `scripts/kutubxona.py` (katalog, tanla, yukla, matn, qidir, qidir-sayt) va SKILL.md 1.1-bo'limi.
- Topilgan usul: ochiq JSON API (`/api/materiallar`, `/api/materiallar/<id>/fayl?yuklab=1`), login shart emas. Fayllar OCR qilingan, PyMuPDF bilan o'qiladi.
- Sinov: katalogda 2586 material. Parazitologiya/entomologiya bo'yicha 230 tasi tanlandi (~530 MB). 230 tasidan ham matn olindi, matnsiz fayl yo'q.
- Muhit: Linux sandbox, PowerShell yo'q. `pip install` faqat `--target` bilan ishladi.

## 2026-11-13 — Yangi seans: Parazitolog-vrach oliy toifa (148 mavzu)

- Manba: `mavzu-paraz-vr-oliy/Parazitolog-vraç-oliy-toifa.docx` (149 qator: 1 sarlavha + 148 savol).
- Natija: `mavzu-paraz-vr-oliy/Mavzu/`. Rol: Parazitolog-shifokor (oliy toifa).
- Kutubxona: xayrullokomilov.uz/kutubxona (1.1-bo'lim usuli). Ruxsat berilgan saytlar: `ruxsat-berilgan-saytlar.zip`.

## 2026-11-13 — 1-partiya (001–010) tayyor, tasdiq kutilmoqda

- Natija: `Mavzu/001.docx`–`010.docx`, spec: `_build/specs/001–010.json`. Builder: 10 OK; `check_outputs.py --min 800 --expected 10`: XATO yo'q. So'z: 856–1041.
- Linux muhit uchun qo'shildi: `scripts/check_outputs.py` (check_outputs.ps1 ning Python varianti). `docx` npm paketi `/tmp` da saqlanmadi (sandbox), shuning uchun ish papkasiga o'rnatildi va `NODE_PATH=<ish>/deps/node_modules` bilan ishlatildi.
- Tasdiqlanmagan: 005 (mikstinvaziya ta'rifi iqtibos bilan tasdiqlanmagan), 007 (bezgak individual kimyoprofilaktikasi uchun milliy preparat va doza topilmadi; JSST albendazol/mebendazol dozalari milliy bayonnoma bilan solishtirilmagan), 008 (sanitariya-epidemiologik osoyishtalik to'g'risidagi Qonun sanasi/raqami: kutubxonada fayl yo'q; 121 va 166-son buyruqlarning amaldaligi lex.uz da tekshirilmagan), 009 (olib kirilgan holatlar soni shakllar bo'yicha topilmadi).
- Manbalar farqi: odamda parazitlik qiluvchi gelmint turlari soni — Polejayeva 2017: 287 tur, ~50 keng tarqalgan; 121-son buyruq 6-ilova: 250+ tur, 20+ keng tarqalgan (002 da ikkalasi ko'rsatildi). Odam bezgagi turlari: milliy manbalar 4 tur; JSST 5 tur (P. knowlesi); NCBI StatPearls 6 tur (P. ovale curtisi/wallikeri) — 009, 010 da ko'rsatildi.
- Ochiq savol (foydalanuvchiga): so'z hisobi qoidasi (sarlavha va adabiyotlar hisobga kirmaydi) tasdiqlanishi kerak.

## 2026-11-13 — Foydalanuvchi tasdig'i va yakuniy holat: 148 ta mavzu

- Foydalanuvchi tasdiqladi: so'z hisobi qoidasi (sarlavha va adabiyotlar hisobga kirmaydi, minimum 800) va 1-partiya uslubi. PR/branch tartibini agentga qoldirdi: barcha mavzular `mavzular-1-partiya` branchida (PR #2), skill PR #1 da.
- Usul: 011–148 mavzular 15 ta mavzuiy guruhga bo'linib, parallel agentlar bilan yozildi (umumiy yo'riqnoma `_work/AGENT_BRIEF.md`). 5 ta guruh so'rovlar cheklovi (throttling) tufayli to'xtadi va bittadan qayta ishga tushirildi. Parallel agentlarni 3–4 tadan oshirmaslik tavsiya etiladi.
- `kutubxona.py` ga `bitta` buyrug'i qo'shildi (ID bo'yicha yuklash); `qidir` endi `index.json` ga bog'liq emas (parallel ishlashda xavfsiz).
- Sarlavhalar: manba matni saqlandi, faqat qo'shilib ketgan so'zlar ajratildi (090, 096, 115, 138). Imlo xatolari manbadagidek qoldirildi (017 «Sprogoniya», 120 «JSSV», 139/140 «Kriptosporoidoz»), matnda to'g'ri atama ishlatildi.
- Takror savollar: 044 va 059 — bir xil savol, matni aynan bir xil. O'xshash savollar (12/13, 26/27, 29/147, 79/83/137/82, 121/138, 128/142, 130/143, 146/148, 7/30) kontekst bo'yicha alohida yozildi.
- Tekshiruv: `check_outputs.py --min 800 --expected 148` — XATO yo'q; so'z: 837–1403.
- Ma'lum muammolar: cdc.gov 403 qaytardi (CDC manbalari kam); 1541 (Cherepanov atlas) OCR qilinmagan; ayrim taqdimotlar (1593, 1578, 1564–1567, 1570, 1571) faqat rasm; ayrim jadvallar OCR da buzilgan (1523, 1546, 1525). Batafsil: `_build/hisobot.md`.

## 2026-11-13 — «Esse» so'zi «mavzu» bilan almashtirildi

- Foydalanuvchi so'rovi: matn esse emas, esse usulida yozilgan ilmiy maqola; «Esseda...» kabi so'zlar olib tashlansin, «esse» o'rniga «mavzu» ishlatilsin.
- Amal: 148 spec'da 187 ta almashtirish (esseda→mavzuda, Esseda→Mavzuda, essedagi→mavzudagi, essega→mavzuga, esse→mavzu, shuningdek essada/Essada imlo variantlari). Tibbiy atamalar (rekrudessent, rekonvalessent, immunoflyuoressensiya) o'zgarmadi. Barcha 148 .docx qayta qurildi: XATO yo'q, so'z 837–1403; .docx ichida «esse/essa» qolmagan.
- SKILL.md 3 va 3.1-bo'limlariga qoida qo'shildi.

## 2026-11-13 — Repetitorlik uslubidagi bo'limlar olib tashlandi (ilmiy maqola formati)

- Foydalanuvchi so'rovi: «Laboratoriya xodimi uchun amaliy xulosa», «Savolga javob ...», «imtihonda ...», «Laborant uchun», «Imtihon uchun qisqa javob», «Eslatma», «Laborant vazifalari», «Misol»/«Klinik misol»/«Tashxis misoli»/«Amaliy misol», «Takrorlash uchun savollar», «Tasdiqlanmagan ma'lumotlar» kabi bo'limlar olib tashlansin va skillga kiritilsin. Bu ilmiy maqola, repetitorlik kursi emas.
- Amal (148 spec):
  - 140 ta «Tasdiqlanmagan ma'lumotlar» (va «... va farqlar») bo'limi, «Shartli hisoblash misoli» (019), «Boshqa misollar» (007) olib tashlandi. Mazmuni `_build/tasdiqlanmagan.md` ga arxivlandi.
  - Sarlavhalar: «Parazitolog-shifokor uchun ahamiyati», «Parazitolog va entomolog uchun ahamiyati» → «Amaliy ahamiyati»; «Parazitolog va laborant uchun ahamiyati» → «Usul tanlashning amaliy ahamiyati»; «Olmaliq misoli», «Farg'ona viloyati misoli», «O'zbekistondagi misol: Buxoro», «Spetsifik tashuvchilarga misollar» → faktik nomlar.
  - Kirishdagi «tasdiqlanmagan jihatlar oxirida yoziladi» va'dalari, «Bu savol/Ushbu savolda/Savol sarlavhasidagi/asosiy savolga javob» iboralari, attestatsiya savollari ro'yxatiga havola (019) olib tashlandi yoki ilmiy ifoda bilan almashtirildi.
  - Faqat olib tashlangan bo'limlarda ishlatilgan manbalar ro'yxatdan chiqarilib, havolalar qayta raqamlandi (14 faylda).
  - 7 fayl 800 so'zdan kam qoldi (061, 062, 063, 070, 130, 131, 141); har biriga manbadan (1524, 1519, 1520, 1559, WHO leishmaniasis fact sheet) bitta mazmunli abzats qo'shildi.
- Tekshiruv: 148/148, XATO yo'q, so'z 804–1314.
- Skill: SKILL.md yangi 3.2-bo'lim (taqiqlangan bo'lim va iboralar), 3.1 tuzilmasi yangilandi; sources-policy.md; `check_outputs.py` taqiqlangan sarlavha va iboralarni XATO deb belgilaydi.

## 2026-11-15 — Yangi seans: Parazitolog-vrach oliy toifa, mavzularni qayta ishlash (Mavzu.zip)

- Manba: `D:\TEST\Parazitologiya\Vraç-par\Oliy-toifa\Mavzu.zip` (148 ta tayyor `NNN.docx`, har biri ~1000 so'z, adabiyotlar bilan). Natija: `...\Oliy-toifa\Mavzu`. Ish papkasi: `...\Oliy-toifa\_build` (src/txt — manba matnlari, specs — yangi specs). Mavzular ro'yxati: `_build\topics_corrected.txt` (148). Rol: Parazitologiya bo'yicha oliy toifali shifokor. Qo'shimcha: `D:\KUTUBXONA`, `xayrullokomilov.uz/kutubxona`, internet.
- Foydalanuvchi talablari (seans, 2026-11-15): mavzu esse uslubida yoritiladi; havola abzats oxirida; manbaga ishora gaplar yozilmaydi («Falon manbada ... deyilgan» kabi); rol shaxsiy nomidan gapiradi; manbaga faqat `[1…]` havola; adabiyotlar oxirida sana (yil); avval reja ko'rsatiladi; kerak bo'lsa skill qoidasini o'zgartirib qayta yoziladi.
- Skill o'zgarishi: SKILL.md 3.3-bo'lim (manbaga ishora taqiqi, shaxsiy ovoz, havola, adabiyot yili); `check_outputs.py` BANNED ro'yxatiga «manbaga ishora» qoidasi (manbada, manbalarda, manbaga, deyilgan, yozilgan, o'quv qo'llanma, ma'lumotlarga ko'ra) qo'shildi.
- Qayta yozish usuli: har bir mavzu manba matni asosida (faktlar, raqamlar va adabiyotlar saqlanadi), esse uslubida, 12–13 bo'lim, har bo'limda 2 abzats. Yangi raqam o'ylab topilmaydi.
- Ish papkasi (seans): `_build\specs_v2\NNN.json` (yangi specs), `_build\BRIEF_v2.md` (qoidalar). Eski `_build\specs` — 2026-11-13 seansidan qolgan, ishlatilmaydi.
- Holat (2026-11-15): 001–148 `Mavzu` ga yozildi; `check_outputs.py --min 800 --expected 148` XATO yo'q (800–1274 so'z). Tekshiruvda qisqa chiqqan 127, 130, 139, 143 kengaytirildi; ishlatilmagan adabiyotlar (083, 084, 096, 098, 100, 109) matnda havola qilindi.
- Tuzatish: `check_outputs.py` manbaga ishora ro'yxati aniqlashtirildi (manba(da|ga|dan|lar...), deyilgan, yozilgan, darslik, qo'llanma, taqdimot, atlas, vikipediya, «ma'lumotlariga ko'ra», ta'kidlan, qayd etil). «manba» so'zining o'zi (zararlanish manbai) taqiqlanmaydi.
- Qoida: dori dozalari (mg/kg) milliy protokol bilan tasdiqlanmagan bo'lsa matnga kiritilmaydi, faqat sxema/muddat yoziladi.

- 2026-11-16: 148 ta mavzu qayta yozildi; manbaga ishora (protokol/hujjat/adabiyot/me'yor/tavsiyasi/standart...) va birinchi shaxsdagi shaxsiy fikr (men/mening) matnlardan olib tashlandi. check_outputs.py ga ikki yangi qoida qo'shildi; --expected 148: Barcha tekshiruvlar o'tdi.
- 2026-11-16: SKILL.md 3.3 yangilandi: manba nomi bilan izoh va birinchi shaxs shaxsiy fikr taqiqi (men/ekanman/-shim/-amiz, mamlakatimiz) qo'shildi; eski 'shaxsiy ovoz (men)' tavsiyasi olib tashlandi. check_outputs.py bilan mos.

## 2026-11-16 — Mavzu matnlari manbaga ishora va birinchi shaxsdan tozalandi

- Tekshiruv: I-toifa\Mavzu (150 ta NNN.docx). Boshlang'ich holat: 148 ta faylda manbaga ishora gaplar (qo'llanma, yo'riqnoma, taqdimot, darslik, JSST ma'lumoti, «yozilgan»/«ko'ra» bilan) va 064.docx da birinchi shaxs («bizning»).
- Tuzatish: har bir belgilangan gap manba nomisiz, fakt, raqam va [n] havola saqlangan holda qayta yozildi. Sarlavhalardan manba so'zi olib tashlandi (021.docx: «Yig'ma hujjatdagi» -> «Yig'ma ro'yxatdagi»).
- Zaxira nusxa: I-toifa\Mavzu_zaxira_1.
- Natija: 150/150 OK. Tuzilma (paraflar soni, adabiyot ro'yxati) o'zgarmadi. So'z soni o'rtacha 28 ga kamaydi, eng kami 800 (barchasi >= 800).
- check_outputs.py qoidasi o'zgartirildi: manba iborasi gap darajasida tekshiriladi (manba nomi + ishora fe'li/«ko'ra» birga). «infeksiya manbai», «yozilgan» (manba ishorasisiz) va atoqli otlar (Andaman, Neman, ISEMIZ) endi xato emas. Birinchi shaxs faqat kichik harfli so'zlarda tekshiriladi.
- Ochiq: tekshiruvchi qoidasi SKILL.md 3.3 ning sharhi. Aniq ro'yxat foydalanuvchi tomonidan tasdiqlanishi kerak.

## 2026-11-16 — Yangi seans: Par-pom oliy toifa (148 mavzu), qayta yozish

- Manba: `D:\TEST\Parazitologiya\Par-pom\Oliy-toifa\Mavzu-par-pom-oliy.zip` (148 ta NNN.docx, 804–1314 so'z). Natija: `...\Oliy-toifa\Mavzu`. Ish papkasi: `...\Oliy-toifa\_build`. Rol: Parazitologiya bo'yicha oliy toifali shifokor. Qo'shimcha: `D:\KUTUBXONA`, sayt kutubxonasi, internet.
- Solishtirish: 147/148 fayl tekshiruvdan o'tmadi (1838 ta manbaga ishora gap; abzatslarning 3% i 45–55 so'z oralig'ida; 954 adabiyot yozuvidan 949 tasi yil bilan tugamaydi, 242 tasida yil yo'q; bitta manba 5 xil yozilgan). Foydalanuvchi rejani tasdiqladi: hammasi qayta yoziladi.
- Foydalanuvchi qarori: qabul mezoni o'rnatilgan `check_outputs.py` (gap darajasidagi qoida); zip ichidagi eski nusxa faqat ma'lumot uchun yurgiziladi.
- Usul: matn qo'lda `_build\draft\NNN.txt` ga yoziladi (sarlavha, bo'limlar, abzatslar, `@refs` kalitlari); `_build\tools\mkspec.py` uni `specs\NNN.json` ga aylantiradi va abzats hajmi (45–55 so'z), Kirish/Xulosa tuzilmasi, havola o'rni, taqiqlangan iboralar, adabiyot yilini tekshiradi. Adabiyotlar yagona `_build\refs.json` dan olinadi: har yozuv yil bilan tugaydi.
- Kutubxona: `_build\tools\libprep.py` 228 material matnini tayyorladi (160 tasi `D:\KUTUBXONA` dan hajmi bo'yicha moslab, 68 tasi saytdan). PyMuPDF `_build\pylib` ga o'rnatildi. Matnsiz: 1564, 1573.
- 1-partiya (001–010): 10/10 OK, 1191–1298 so'z, 13–14 bo'lim, abzatslar 45–53 so'z, adabiyotlarning hammasi yil bilan tugaydi. Eski (zip) tekshiruvchi faqat 008 da «standartlari» so'zi uchun xato beradi (166-son buyruq mazmuni).
- Manba o'zgarishlari: Vikipediya (ID 1528) va StatPearls NBK538333 (sahifa ochilmadi) olib tashlandi; PMC3623376 to'ldirildi (Singh B., Daneshvar C., Clin Microbiol Rev, 2013); BM-SOM-08 (ID 2104, yil yo'q) o'rniga 121-buyruq 6-ilovasi; WHO Malaria fact sheet sanasi 04.12.2025. Dozalar (albendazol 400 mg, mebendazol 500 mg) milliy bayonnoma bilan solishtirilmagani uchun 007 dan chiqarildi. Ro'yxat: `_build\tasdiqlanmagan.md`.
- Saboq: sanamasdan yozilgan 3 gapli abzats odatda 40–44 so'z chiqadi; 45–55 ga tushishi uchun har gap 16–18 so'z bo'lishi kerak. Bo'lim sarlavhasi tekshiruvda keyingi abzatsning birinchi gapiga qo'shiladi, shuning uchun sarlavhada «hujjat», «standart», «bayonnoma» so'zlari ishlatilmaydi.
- Ochiq savol: SKILL.md 3.1 dagi «13–15 bo'lim = 800–870 so'z» hisobi 45–55 so'zli abzats qoidasiga mos emas (13 bo'limda ~1200 so'z chiqadi). Foydalanuvchi qaysi biri ustun ekanini tasdiqlashi kerak; tasdiqlangach SKILL.md yangilanadi.

## 2026-11-17 — Par-pom oliy toifa: 1–40 tayyor

- Natija: ...\Oliy-toifa\Mavzu\001.docx– 40.docx; check_outputs.py --min 800 --expected 40: XATO yo'q; so'z 1191–1441.
- Qoida: 45–55 so'zli abzatslar, har abzatsda 2–3 gap, havola abzats oxirida, Kirish ikkinchi abzatsi «Ushbu mavzuda» bilan boshlanadi, manbaga ishora gap va «savolga javob» iborasi yo'q.
- Adabiyotlar: yil bilan tugaydi; ishlatilmagan manba qoldirilmadi.
- Tekshirish: 001–010 dozalar va davolash sxemalari src_txt va kutubxona matni bilan solishtirildi (ID 1546, 1559). Ichki manbaga ega faktlar saqlandi, tasdiqlanmagan dozalar chiqarildi.
- Qolgan: 041–148 (108 ta). Ish HOLAT.md da.

## 2026-11-17 — Yangi seans: rol va «Bu esa» taqiqi

- Rol: Parazitolog, oliygoh o'qituvchisi (ilmiy-pedagogik ohang, shaxsiy ovozsiz). Manba: paraz-pom-oliy-toifa.docx (148 mavzu), natija: Oliy-toifa\Mavzu.
- Foydalanuvchi qarori: «Bu esa…» kabi jumla ishlatilmaydi. SKILL.md 3.1 dan «Bu esa» bog'lovchisi olib tashlandi; check_outputs.py da `\bbu(ni|lar|nda|ning|dan)? esa\b` XATO deb belgilanadi.
- Topilma: mavjud specda ibora 1546 marta (69 fayl), asosan avtomatik to'ldirilgan ortiqcha bo'lak («..., bu esa ... [n]»). Spec nusxasi: _build\specs_zaxira_20261117.
- Qaror: mavjud specdan davom etiladi (foydalanuvchi tanlovi).
- Natija (2026-11-17): 001–148 `Oliy-toifa\Mavzu` ga qayta qurildi. check_outputs.py va check_outputs.ps1: XATO yo'q, 148/148, so'z 812–1456. «Bu esa» 1546 ta bo'lak specdan olib tashlandi; 137 da 800 dan kam chiqqani uchun mazmunli gap qo'shildi.
- Foydalanuvchi qarori (2026-11-17): mavjud specdan davom etish. Ochiq qolganlar: abzatslarning bir qismi 45 so'zdan qisqa (taxminan 1300 ta); «Uslubiy tavsiyalarga ko'ra», «Milliy tartibda» kabi manbaga ishora shaklidagi iboralar tekshiruvchida ushlanmaydi (taxminan 450 ta).

## 2026-11-17 — Manbaga ishora (1-bosqich)

- Foydalanuvchi roziligi: «Milliy tartibda», «Davolash tartibida», «Uslubiy tavsiyalarda», «Tibbiy ishda» kabi gap boshidagi ishora iboralari neytral shaklga o'tkazildi (622 gap: 539 qoida bilan, 83 qo'lda). Fakt to'g'ridan-to'g'ri aytiladi, ishora fe'li («ko'rsatilgan», «aytilgan», «qayd etilgan») o'rniga fe'lning o'zi yoziladi.
- Zaxira: `_build\specs_zaxira2_20261117` (shu bosqichdan oldingi spec).
- Natija: 148/148, check_outputs.py va .ps1 XATO yo'q, so'z 812–1456.
- Qoldi (2-bosqich): gap o'rtasidagi ishora («..., milliy tartibga ko'ra ...», taxminan 209 gap) va «Ma'ruzada», «kitobda», «buyruqda» + «ko'rsatilgan/qayd etilgan» (taxminan 800 gapgacha, ba'zilari ma'lumot sifatida o'rinli). Tekshiruvchi bularni ushlamaydi.

## 2026-11-17 — Manbaga ishora (2-bosqich) va tuzatish

- Tuzatish: 1-bosqichdagi yangi spec `specs` ga ko'chmagan edi (PowerShell `-Filter "[0-9]*.json"` ishlamaydi), shu sababli 1-bosqich natijasi Mavzu ga tushmagan. Endi `Where-Object { $_.Name -match '^\d{3}\.json$' }` ishlatiladi. Bundan oldingi hisobotdagi «622 gap» natijasi Mavzu da emas edi.
- 2-bosqich (hammasi bir o'tishda, `specs_zaxira2_20261117` dan): gap boshidagi ishora iboralari (milliy tartib, davolash tartibi, uslubiy tavsiyalar, ma'ruza, kitob, nashr, buyruq/ilova, mualliflar, JSST ma'lumot/hisob-kitob) olib tashlandi, fe'l to'g'ridan-to'g'ri shaklga o'tkazildi (1787 gap, shundan 83 tasi qo'lda). Qarama-qarshi gaplarda «Bir tavsifda ..., boshqasida ...» qo'yildi. Gap o'rtasidagi «...ga ko'ra» iboralari olib tashlandi.
- Nominalizatsiya qoidasi aniqlandi: «-ashi/-ishi/-masligi/-gani/mumkinligi» faqat hammasi bir butun o'tkazilsa; tegishlilik kelishigidagi (-ning) ot yonida o'tkazilmaydi.
- Zaxira: `_build\specs_zaxira3_20261117` (2-bosqichdan oldingi `specs`; aslida 1-bosqichdan oldingi holat), `_build\specs_zaxira2_20261117`.
- Qoldi: taxminan 290 gap, asosan «manbalar orasidagi farqlar» bo'limlarida («ma'ruzada ..., kitobda ...», «121-son buyruq ilovasida ...»). Ular bilan farq ochiq ko'rsatilgan, qo'lda qayta yozish kerak.

## 2026-11-17 — Manbalar farqi: bittasi qoldiriladi (1-partiya)

- Foydalanuvchi qarori: manbalar farqi bayon qilinadigan bo'limlarda kuchli va yangi manba qoldiriladi. Qoida SKILL.md 3.4 da.
- Qamrov: 91 spec, taxminan 228 bo'lim (kalit so'zlar bo'yicha qidiruv). 1-partiya: 006, 010, 012, 013, 014, 017, 018, 020, 035, 036 (10/10 qurildi, XATO yo'q).
- Asboblar: `_build\patches_farq\NNN.json` (par/sec/del), `tools` dagi `apply_patch.py` (adabiyotlarni tozalab qayta raqamlaydi). Zaxira: `_build\specs_zaxira4_20261117`.
- Asosiy qarorlar: 012 va 013 da Jahongirov 2016 darsligi qoldi (taqdimot va 2009 uslubiy qo'llanma farqli joylarda olib tashlandi); 013 da Kuliyeva bilan taqqoslash bo'limi olib tashlandi; 010 da JSST 2025 (5 tur); 017 da Jahongirov (bir daraja, bir yil, milliy); 020 da 2016 davolash tartibi (121-son 2015 dan yangi); 036 da 2016 darsliklari JSST 2013 dan yangi.

## 2026-11-17 — Manbalar farqi: bittasi qoldiriladi (yakun)

- Foydalanuvchi tasdig'i bilan 3.4-qoida barcha spec'larga qo'llandi: zid joylarda kuchli va yangi manba qoldirildi, «Bir tavsifda ..., boshqasida ...» shakli olib tashlandi, foydalanilmay qolgan adabiyotlar chiqarilib qayta raqamlandi.
- Qamrov: taxminan 90 spec; patchlar `_build\patches_farq`, zaxira `_build\specs_zaxira4_20261117`. Kirish abzatslaridagi «asarlar o'rtasidagi farqlar ...» gaplari `strip_intro.py` bilan olib tashlandi.
- Natija: 148/148, check_outputs.py va .ps1 XATO yo'q, so'z 814–1408.
- Ochiq: ayrim joylarda qaysi manba nimani aytgani `src_txt` dagi ishora bo'yicha aniqlandi (089, 095, 106, 136); hujjatlararo mosligi qo'lda tekshirilgan: gelmint turlari soni (002/003), bezgak chivinlari (012–014, 035). Qolgan nomli ishoralar (taxminan 5 abzats) farqli emas, alohida ma'lumot.

## 2026-11-17 — 3.4-qoida skill'ga to'liq kiritildi

- SKILL.md 3.4: kuch darajalari (A/B/C), tanlov tartibi, matn talablari, ish tartibi, manba aniqlanmasa nima qilish va hisobotga yozish.
- check_outputs.py: «Bir tavsifda», «ikki asar», «asarlar o'rtasidagi farq» iboralari XATO. check_outputs.ps1 ga bu qoida qo'shilmagan (python variant asosiy).
- Mavzu (148 fayl) yangi tekshiruvdan o'tdi: XATO yo'q.

## 2026-11-19 — Gigiyena (vrach, oliy toifa): sarlavha formati va nomlarni tuzatish

- Seans: manba `D:\TEST\Gigiyena\Vraç\Oliy-toifa\Gigiyena-vr-oliy.doc` (.doc, LibreOffice bilan .docx nusxaga o'tkazilib o'qildi), natija `...\Oliy-toifa\Mavzu`, rol: gigiyenist mutaxassis-o'qituvchi, kutubxona: xayrullokomilov.uz/kutubxona + internet. 179 mavzu (3–181-qatorlar).
- Foydalanuvchi qarori: sarlavha `N.[sarlavha]` shaklida raqamlanadi (`1-mavzu.` shakli o'rniga). SKILL.md 3 va 4-bo'lim, build_docx.js izohi yangilandi.
- Foydalanuvchi qarori: manbadagi mavzu nomlarining imlosi va kirill harflari tuzatiladi (aralash alifbo, apostrof, qo'sh tirnoq, `;`). SKILL.md 3.5-bo'lim qo'shildi.
- Foydalanuvchi qarori: 178–181-mavzular (normativ-huquqiy hujjatlar, davlat sanitariya nazorati) ham ilmiy maqola sifatida, qonun va SanQvaN asosida yoziladi.
- Eslatma: o'rnatilgan skill ichma-ich papkada (`topic-docx-packager\topic-docx-packager`); `D:\TEST\Skill-topic-docx-packager.zip` yangilanmadi.

## 2026-11-19 — Sanitariya normalari birinchi o'rinda

- Foydalanuvchi qarori: barcha mavzularda avval sanitariya qoidalari, normalari va standartlar (SanQvaN, SanPiN, MU/MUK, PDK, O'zDSt/GOST, ShNQ) ishlatiladi. SKILL.md 3.6-bo'lim va sources-policy.md 1-bo'lim yangilandi.
- Raqamli me'yorlar faqat shu hujjatlardan olinadi; mos hujjat topilmasa, hisobotda alohida ko'rsatiladi.

- 2026-12-01: Sarlavha formati `N. sarlavha` (raqam, nuqta, bo'shliq). Mavzular soni 149 (1-qator rol sarlavhasi). Imlo tuzatishlari `_build/titles.json` da. Natija: natija-oliy/.
- 2026-12-01: Partiya 1 (001–010) tayyor, check_outputs: XATO yo'q. 006, 010 da bo'lim nomi «Sanitariya qoidalarida aniq ko'rsatilmagan jihatlar» -> «Amaldagi tartibning qamrovi» (3.2).
- 2026-12-01: Foydalanuvchi qarori: adabiyotlar soni mavzuga tegishli manbalar soniga qarab; har mavzuga JSST/CDC manbalari qo'shiladi (tekshirilgan URL bilan); so'z hisobi qoidasi tasdiqlandi. 001–010 ham shu qoida bo'yicha to'ldiriladi.
