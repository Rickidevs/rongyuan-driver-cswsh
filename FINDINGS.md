# CSWSH Vulnerability — RongYuan Tech Keyboard/Mouse Driver

## Vendor
**Shenzhen RongYuan Technology Co., Ltd.** (深圳市榕源科技有限公司)
- Domains: `rongyuan.tech`, `qmk.top`
- Backend API: `api.rongyuan.tech:3814`, `api2.qmk.top:3816`
- Role: OEM/ODM — develops the unified Electron driver used by **312 brands** and **2909 device profiles**

## Affected Brands (312 total)

All 2909 device profiles below come from the device database built into the driver itself (`resources\app\dist\static\js\main_bee701c0.js`). Brand names are given exactly as in the database's `company` field, with the number of profiles and every model name listed for that brand.

| # | Brand | Profiles | Models |
|---:|---|---:|---|
| 1 | rongyuan | 381 | 2986, 61K-KB, 7175, 7193, 7268-B, 75V3, 75V5, 87K-KB, 940v3, 940V5, Airkey108, AL98, anna_test_KB1, anna_test_KB2, AP61, B0K11, BT980, C108, C108S, C68, C84, C87, C87P, C98 PRO, CD108HR, CD87HR, CR75, CX30, CX41, CX68BUG, dk2017, DK2926, DZ61, F108, FA108T, FD75T, FD98P, FD98T, G16-B, G18-2-3311, G18-2-YJ-ZC28, G63-2, G63-YJ-ZC28-3395, Gaming Keyboard, GK6940G, GK6940G PRO, GK6940G SE, GK6940GW, GK8157G, GK8157G PRO, GK8157G SE, GK8157GW, GK8157GW PRO, GK900, GM308, GM308 UK, GP108, GT60, GZK61, H70, Hero68 pro, Hero68 ultra, HF068 P, HF068 PRO, HF68, HH100, HH100-01, HH22, HH84, HJK685, K181-61, K21, K22, K260 Ditto HE, K260 UK Ditto HE, K261 Ditto HE, K261 UK Ditto HE, K262 Ditto HE, K262 UK Ditto HE, K263, K263 Magneton, K263 UK, K263 UK Magneton, K264, K264 Magneton, K264 UK, K264 UK Magneton, K265, K265 Magneton, K265 UK, K265 UK Magneton, K390, K431T, K432T, K433P, K433T, K62-KP, K72-KP, K96 Max, K96Max, KA100, KA82, KB985, KF068, KF103, KF109, KF203, KG020B, KG080, KW75 PLUS, KX75, KZ002, LP87, M600S, M701, MATATAKI - JP, MK-620, MK006 Mag, MK1061, MK11-65, MK129, MK2087, MK20T, MK230US, MK231US, MK232US, MK300, MK301, MK306, Mk606, MK606, MK608, MK620, MK621, MK622, MK636, MK806, MK810, MK821, MK825, MK826, MK856, MK9, MK902, MKeyPro75, MONO 8888, MX8.2, NB1041PRO, PAN108 Common, PAN1086 Common, PL98A, R2-C, ROYUAN108, SG8948, SG8960, SG8972, SG9022, SG9027, SHO-201, SK5 PRO, Sky 64, Sky100Pro, Sky61, sky61-3, sky61-4, Sky61Pro, SMK82 V2, TGK332, Titan 60, TITAN68, TK035, TK568, V83Max, VL61, VL61S, VL68, VL84, VL96, X118, X7, XJ80, Y108, Y87, YC3123, YC3123 5025, YC3123 Magnetism, YC3123 Magnetism2, yc_common, YK600, YK700 24, YK700 BT, YT186, YYX-112, YZW3151, yzw_cl87_2m, yzw_k980, Z15, ZERO75, 圣火令75, 圣火令98, 汉武帝68V2, 狂麟0824, 狂麟VL96 |
| 2 | akko | 219 | 3061S BR, 3061S BR HE, 3061S HE, 3061S HE US, 3061S ISO HE, 3068B Plus, 3068B Plus ABNT2, 3068BEU Plus, 3068BP-ISO(DE), 3068BP-ISO(NE), 3068BP-ISO(UK), 3068S, 3068S ABNT2, 3084B, 3084BP-ISO-UK, 3084S, 3087 V3, 3087rf, 3098, 3098B, 3098B Plus, 3098B White, 3098BP-ISO-DE, 3098RF, 3098S, 3108rf, 5075B HE, 5075B Plus, 5075B Plus+, 5075B Plus-S, 5075B V2 HE, 5075B White, 5075BP-ISO-DE, 5075BP-ISO-NE, 5075BP-ISO-UK, 5075S, 5075S ABNT2, 5075S HE JP, 5075S+, 5075S-ABNT2, 5075S-ISO-DE, 5075S-ISO-NE, 5075S-ISO-UK, 5087-ISO-UK, 5087B HE, 5087B Plus, 5087B V2, 5087B V2 HE, 5087BP-ISO-DE, 5087BP-ISO-NE, 5087BP-ISO-UK, 5087S, 5087S JP, 5087S V2, 5087SEU, 5098B, 5098B DE, 5108B Plus, 5108BEU Plus, 5108BP-ISO-UK, 5108S, 6104, ACR Alice+, ACR Pro68, ACR Pro68+, ACR Pro75, ACR Pro75+, ACR TOP101, ACR TOP40, AG one Pro 8K, Akko 3068B, Akko 3098B, Akko 5087, Akko 5108B, Alice+, JIN01, MG108, MG75S ABNT2, MOD003/004, MOD005, MOD006, MOD007, MOD007 flex, MOD007 ISO HE, MOD007 V2-ISO-UK, MOD007B HE, MOD007B ISO, MOD007B ISO HE, MOD007B PC, MOD007B V3 HE, MOD007B-HE, MOD007PC-CX, MOD007S, MOD007S HE, MOD008, MU01, MU02, PC75B Plus, PC75B Plus+, PC75S, PC75S+, PC98B Plus+, SPR67, SPR75, TOP75, TOP75B |
| 3 | EPOMAKER | 131 | Aura75, Click, Cypher 81, Cypher 96, DS87, DynaTab 75, DynaTab 75X, Eclair 75, EP108, EP21, EP64, EP68, EP75 pro, EP84, EP84 PLUS, EP84 pro, EP87, Epomaker M65, HE65 Mag, HE65 Mec, HE68 Mag, HE75 Mag, KF850 UK, KF850-P UK, M1, M1 Pro, RT100, RT65, RT80, Shadow-X, Skyline 87, TH-21, TH100, TH66, TH68, TH80, TH80 ISO, TH80 SE, TH80X, TH96, th96 WAP, TH98, TK68 |
| 4 | 腹灵 | 104 | 220 WAP, AO98, CMK61, CMK68, CMK75, CMK87, CMK98, CMK98PRO, FL1080, FL680, FL680WAP, FL750, FL870, FL980CPM, FL980V2, FL980V3, Flame65, Flame65Pro, Flame65S, G68A, G68B, Geo65, Geo75, GP108, GP75, K239B, K247B, K264, MK PAD, MK100, MK104, MK210, MK750, MK870, MK870 PRO, MK870PRO-ISO, OG104, OG98, OG98-ISO, Optical CMK75, Q75, Q75-ISO, Q75-knob, X80, Xboard, Xboard HL |
| 5 | MonsGeek | 87 | FUN60, FUN60 MAX, FUN60 PRO, FUN60 PRO UK, FUN60 Ultra, FUN60 Ultra UK, FUN75, ICE75, M1, M1 HES, M1 ISO HE, M1 Pro, M1 V5 HE, M1 V5 UK, M1W, M1W HE, M1W ISO HE, M1W Pro, M1W V5, M1W-ISO-UK, M2, M3, M3W, M3W HES, M5, M5W, M6, M7W, MG108, MG108B, MG108W, MG75, MG75B HE, MG75S, MG75S HES, MG75W |
| 6 | Keydous | 74 | 98CP（1030）, AJ68, AJ68-CP, NJ68, NJ68 AP, NJ68 AP500, NJ68 CP, NJ68 Pro, NJ68 PRO-CP, NJ68 WAP, NJ68-C, NJ80, NJ80 AP, NJ80 AP500, NJ80 AP600, NJ80 WAP, NJ80-C, NJ80-CP, NJ80SOC, NJ81, NJ81-CP, NJ81-ED, NJ81S, NJ81S-ED, NJ87, NJ98, NJ98 CP, NJ98 EP-DE, NJ98 EP-ES, NJ98 EP-FR, NJ98 EP-IT, NJ98 EP-UK, NJ98 UK, NJ98-CP |
| 7 | ROYALAXE | 73 | 3016a, A98, AL98, D98, F75, K402t, K403t, K411t, K68, L75, L98, R100, R108, R68, ROYALAXE R87, ROYALAXE Y68, XL98, Y68, Y87, Y98 |
| 8 | AttackShark | 59 | K75RGB, K85, K86RGB, K87, M67, M86, R2, R3, R6, X1, X3PRO, X65, X65HE, X65PRO, X68, X68HE, X68PRO HE, X6PRO, X85PRO, X86, X98PRO |
| 9 | HEXGEARS | 59 | A1, BOX 710, C4, E2, E2S, E4, U2, U3, U4, V99, Y10, Y2, Y3, Y5, Y7, Y8, Y9, Z2, Z2 Pro |
| 10 | YUNZII | 51 | AL66, B75 PRO, B75pro, RT68, RT75, RT80, YUNZII AL75, YUNZII B75 PRO, YUNZII L75, YZ-21, YZ19, YZ68, YZ75 Pro, YZ84, Yz84 pro, YZI, YZI108, YZI66, YZI84 |
| 11 | 凯酷 | 47 | CZ75, Gz-68, GZ-87, GZ84, K19, K21, K21 PRO, KC-84, KC108, KC21, KC68, KC75 pro, KC84, KC84 pro, Mixakye-K75, YZ68CZ, YZ75CZ |
| 12 | AJAZZ | 42 | AC067, AC081, AK35iPro, AK40Pro, AK40S, AK40S 2.4G, AK600 Max, AK600 Min, AK692, AK816, AKC087, K081T, K33T, K515T, K690T, K870T Pro, 机械战警104 |
| 13 | gamakay2 | 40 | CK61, CK68, CK87, Gamakay68, GK75, K61 PRO, LK67, LK67 AP, LK67 WAP, LK75, NS68, TK101, TK68, TK75, TK75-HE, TK75-NEO, TK75-PRO, TK75-SE, TK75-V2 |
| 14 | AJAZZMOUSE | 39 | AJ139 V2 MAX, AJ159 APEX, AJ159 PRO, AJ179 APEX, AJ179 PRO, AK680 MAX, AK680MAX, AK820 max, AK870, ALUX68, ALUX68 MAX, ALUX68 PLUS, APEX |
| 15 | EWEADNV | 38 | K68, K75, UX81, V82 RGB, V82 white, V99, ZAP68, ZAP68Ultra, ZAP87 |
| 16 | VKMS | 36 | Dangle, G63-VK-ZC24-VK, G66, MAG75 Max, Valkyrie M1, Valkyrie VK99 Gaming, VK M1 Pro mouse, VK M2 Pro mouse, VK MAG 75, VK MAG68, VK MAG75 Lite, VK MAG75 Pro, VK99 Gaming |
| 17 | Darmoshark | 34 | K7 PRO, K8, K9, K9 PRO, K980, KT65, KT68PRO, KT75, SK63, SK66, TOP75, TOP75 HALL, TOP75 Magnetic, TOP98 PRO |
| 18 | 比乐 | 34 | Q1-1, Q1-2, SK1, SK11, SK21 PRO, SK3, SK5, SK5 wired, SK6, SK6 wired, SK8, SK8 wired, SK9, SK9 PRO, SK9 wired, SK98 PRO |
| 19 | Fantech | 33 | MAXFIT 61, Maxfit108, Maxfit61 Pro, MAXFIT67, MAXFIT81, Maxfit81HE, Maxfit87, MK911, Tanto, Tanto E, Tanto S |
| 20 | 叠韵创新 | 32 | CK PAD, CK PAD2, CK108, CK181 PRO, CK67, CK68, CK75, CK75 2.0, CK75 3.0, CK75 WHITE, CK85, CK85W, CK98, CK98 2.0, K178-104K, K181-61K, NEXT75 |
| 21 | LTCFn | 29 | common_mouse, GM023, GM024, GM025, GM041, MK-791, MK-791 Pro, MKM071, NB-1041, NB-831, NB-981, NB692PRO, NB841PRO, Neon75 |
| 22 | 键赏家 | 28 | 3MRGB-101, 3MRGB-207, 3MRGB-208, 3MRGB-209, 3MRGB-210, CZ-206, Q1009, 咚坡·丹青手, 咚坡·赤壁 周郎108, 咚坡·赤壁 周郎87, 咚坡·赤壁 周郎99, 苏咚坡键盘10, 苏咚坡键盘6 |
| 23 | OUSAID | 27 | DK67, DK67 V2, DK67Pro, DK67S, DK68, DK68RGB HE, DK82, DK82 HE, KY-MK230 |
| 24 | KEYBOARD2 | 25 | K60, K63, K71, K71A, K72, K77, UX75 |
| 25 | KiiBoom | 25 | Breeze75, KiiBOOM Breeze65, KiiBOOM cybrix 29, KiiBoom21, KiiBoom64, KiiBoom68, KiiBoom81, kiiboom81, KiiBoom81 V3, KiiBoom980, kiiboom980, Phantom 82 |
| 26 | Dukharo | 24 | VN66, VN66 wap, VN80, VN80 WAP, VN80Pro, VN96, VN96 WAP, WAP |
| 27 | DUSTSILVER | 22 | D66, D84, D95, K61, K81-1, K84 |
| 28 | NOPPOO | 22 | C75, C75 PRO, C84, C87P, C98, C98 PRO, choc cat, F108, N75, S100, S68 |
| 29 | bow | 20 | G06, G08, G08RGB, G20, G21, G98, lp84 AP, lp84 WAP, yzw_lp84_norgb |
| 30 | DAGK | 20 | Alloy Pad, Alloy40Pro, DAGK 6064, DAGK 6068, DAGK 6082, DAGK6068, DAGK6098, KG069, MK3108, Sky Pad |
| 31 | MEETION | 20 | Air GW23, Air GW24, Air GW39, MK12, MK14, MK16, MK18 |
| 32 | 鸿丰 | 19 | HF67, HF67 AP, HF67 WAP, HF67K, HF68, KF100, KF1800, KFC100, ProjectLuo67 |
| 33 | UPGaming | 18 | UP-MKGA75-A, UP-MKGA75-J, UP-MKGA75LOW-A, UP-MKGA75LOW-J |
| 34 | VGN | 18 | A75, MK902, VGN211, VGN811, VGN811 Color, VGNMK820 |
| 35 | MORPHUS | 17 | GX922, GX922 UK, GX922-UK, GX968, GX968-UK, GX968WR, GX987, GX987WR, GX987WR-UK |
| 36 | Geanykey | 16 | GK S68, GK S68Plus V2, GK-S68PLUS, S3087, S3087 V100, S68 WAP |
| 37 | LUMINKEY | 16 | LK60-PRO, LK60-PRO-UK, LK75-V2, LK75-V2 UK, LK75V2-Black, LUMINKEY 98, LUMINKEY98 UK |
| 38 | MageGee | 16 | Captain72, Captain75, Captain87, MK-BOX, MK-BOX 61K, SKY81, SKY98 |
| 39 | NINJA108 | 16 | NINJA N1 PRO, NINJA N2 PRO, NINJA104PRO, NINJA108, NINJA84PRO, NINJA87, NINJA87PRO, NINJA96PRO |
| 40 | 首席玩家 | 14 | GI80, MK680, MK680 LITE, MK8 104, MK8 87, MK840, MK87 V2, MK980, MK980 PRO, T98 |
| 41 | GemRise | 13 | GemRise K61, GemRise K64, GemRise K68, GemRise K87, K108, K64, K64 MT KB, K68-BT, K87, k87 |
| 42 | MMD | 13 | K100Max, K87Pro, MMD KM65C-K, MMD KM75C, MMD75, MMD87V2 |
| 43 | Qeeke | 13 | CR-960, CR810, KR-081, KR081, Qeeke Kr081 |
| 44 | XIBERIA | 13 | K870, K980, NP75 |
| 45 | Firstblood | 12 | B18, B2, B6, B67, B81 |
| 46 | KEYCEO | 12 | KY-M660, KY-M680, MK221, MK222 |
| 47 | KYSONASpaceSeries | 12 | KSN M682 Pro, KSN M682 SE, KYSONA Mars Pro, KYSONA Uranus Pro, KYSONA Uranus Se, M512 |
| 48 | KzziK87 | 12 | Kzzi-K87, KZZI-M100, KZZI-M300 |
| 49 | Skyloong | 12 | DT80, GK104, GK75, GK87, NT68 |
| 50 | 虎八兔 | 12 | D68, F75, H98, H98-2, P98, S21 |
| 51 | 蚂蚁电竞 | 12 | AGK75, AGK75 PRO, AGK75 U2, AGK87 |
| 52 | FEKER | 11 | FEKER K75, IK75, IK75 WAP, IK98 |
| 53 | BOYI | 10 | BOYI IK87, BOYI TK96, BOYI75, Hot-swap |
| 54 | AUSDOM | 9 | G03 Pro, G03 Ultra, Hero68, Hero87, Hola98Pro |
| 55 | DAXA | 9 | DAXA M64, DX-M22, M82UX, M82XU |
| 56 | KB | 9 | L102CZ, L82, L82_1M, NS67, Z82 |
| 57 | PIIFOXDRIVER | 9 | DEFENDER 68, ER75, ER95, WALKER 75 |
| 58 | Sky | 9 | 3108, SKY64, Sky64Pro, Sky68 |
| 59 | AlphaLv | 8 | AlphaLv R2, R2 Pro |
| 60 | Domikey | 8 | DMK103, DMK67, DMK81, DMK85 |
| 61 | EGRF24 | 8 | CX30, CX32 |
| 62 | SNX | 8 | G63-2, G63-SNX, SNX-G18 |
| 63 | Tsunami | 8 | MK61Max, MK68Max, MKS68Max |
| 64 | vortexSeriesXmg | 8 | INNO X2M, INNO X2PRO, INNO-X3, Swift 82 |
| 65 | 炫光 | 8 | K01, K98, L102 |
| 66 | MADCATZ | 7 | S.T.R.I.K.E. 11, S.T.R.I.K.E. 8 |
| 67 | MechLands | 7 | Blade 101, Blade 75, Mechlands M75 |
| 68 | Monka2 | 7 | A75 |
| 69 | ABKO | 6 | ABKO AR75, AG75W, K562 |
| 70 | ADOL | 6 | G ONE, G87-HE, G87-HE Ultra |
| 71 | AKOS | 6 | BC68, BC82, BC98 |
| 72 | ColorReco | 6 | CR-F81, F66 |
| 73 | DEARMO | 6 | F33 三模键盘, F81, F87 歼星舰 |
| 74 | EdraVietnam | 6 | EK384, EK384W v2, EK396W v2, K84, yzw_k84_2m, 狂麟0824 |
| 75 | IO1.1PRO | 6 | IO1.1Plus v5.2, IO1.1Pro v6.1, IO1.1ProMax v7.1 |
| 76 | ITOUCLUB | 6 | Itou Alice, Itou65, Itou75V8 |
| 77 | LANGTU | 6 | L10 RGB, L8 RGB, L9 RGB |
| 78 | Miller | 6 | GM081, GM884, GM898 |
| 79 | RXSTORM | 6 | RX980 |
| 80 | SISUN | 6 | KA82, KCC03, KD82 |
| 81 | IF2 | 5 | FK2102_C_BT, FK2102T-C, FK2102T-UK |
| 82 | JINGSU | 5 | KA67, KA87, MS75 |
| 83 | KOVAR | 5 | KOVAR, KOVAR 60, KOVAR TKL, KOVAR WIRELESS |
| 84 | Magicforce | 5 | MF34 |
| 85 | Ractous | 5 | RTK61B, RTK61BP, RTK63B, RTK63P, RTK68BP |
| 86 | REXUS | 5 | RX-D68, RX-D68SF-MAX, RX-D87 |
| 87 | SPMControls | 5 | AL87B-TM, PL87A, PL87B, PL87G |
| 88 | StarBlaze | 5 | StarBlaze-1, StarBlaze-2 |
| 89 | VSPOKeyboard | 5 | 5087B V2-JP HE, 5087S V2-JP HE, VSPO-007, VSPO-KB |
| 90 | 9ZPROZSPECTREGamingTool | 4 | Z Shade pro, Z Spectre |
| 91 | aplusEXP | 4 | Cetus 75, Cetus 98, Zion |
| 92 | AQIRYSmousesoftware | 4 | M32, M60 |
| 93 | ARDORGAMING | 4 | Caster, Hunter, Warlock |
| 94 | ASO75DRV | 4 | AS-O75 KB |
| 95 | ATYT | 4 | A84 |
| 96 | Bee | 4 | X100, X80 |
| 97 | CaluXLuxury | 4 | WIZMAX CaluX |
| 98 | Chilkey | 4 | Paw75 HE |
| 99 | COXCA75 | 4 | COX CA75 |
| 100 | DASFUDE | 4 | K401T |
| 101 | Elite | 4 | Elite, Elite Pro |
| 102 | fg | 4 | FG75, FG98 |
| 103 | FOUNDJOY | 4 | MIX69, MIX69 HE |
| 104 | GeekStarKeyBoard | 4 | GeekStar KeyBoard JK07, GeekStar KeyBoard JK08 |
| 105 | GetriboYKeyboard | 4 | G306Keyboard |
| 106 | GG80AL | 4 | GG80AL Suite |
| 107 | HANSUNGCOLTD | 4 | GK903B, GK908B |
| 108 | IFYOO | 4 | IFYOO-G18, IFYOO-G63 |
| 109 | IZXBC | 4 | IZXBC AN68, IZXBC AN87 |
| 110 | Keyboard | 4 | K66, K80, K87, K98 |
| 111 | KeysMeConsole | 4 | Lunar 01, mars 03 |
| 112 | MACHENIKEK600T | 4 | K600T |
| 113 | MANBUMAO | 4 | MK100, MK84 |
| 114 | MDSKEYWRITER | 4 | MDS75 |
| 115 | MYNK | 4 | GOZO E, MYNK 80X |
| 116 | SARU | 4 | KX-76, KX75 |
| 117 | SKN | 4 | QingLong3.1, SKN 68 |
| 118 | WUSIKEY | 4 | FF101 |
| 119 | XinMengK65Keyboard | 4 | Beat65 |
| 120 | xpower | 4 | Orcus, Quaoar |
| 121 | ZIYOULANG | 4 | X2 |
| 122 | ZONwirelesskeyboard | 4 | keyboard3, keyboard4 |
| 123 | 唯宸 | 4 | K63套件 |
| 124 | 威内 | 4 | TK-61Pro, TK-63, TK-63 Pro |
| 125 | 带带 | 4 | SKW131 |
| 126 | 艾岩 | 4 | MT87 MGX |
| 127 | AMICIS | 3 | AMICIS65, AMICIS80, AMICIS80HE |
| 128 | BK98 | 3 | BK98, BK98S |
| 129 | Blacklyte | 3 | PK001, PK002 |
| 130 | DARKALIEN | 3 | R83 |
| 131 | DAXAPROWIRELESSII | 3 | DAXA PRO WIRELESS II |
| 132 | DURGOD | 3 | K320, MK75 |
| 133 | eclipse | 3 | EC66, Eclipse66 wap |
| 134 | GamingKeyboard | 3 | KB900L, KB904L, KB906L |
| 135 | GM560Pro | 3 | GM560Pro, GM870 |
| 136 | Icedi | 3 | Nk100, Nk100 WAP |
| 137 | K600B82Wireless | 3 | K600-B82 |
| 138 | KConnect | 3 | K-Gaming K18 |
| 139 | KONO | 3 | KN67, Kono 68, Kono 96 |
| 140 | MONSTER | 3 | KM4 |
| 141 | Onten | 3 | OTN-MS661+ |
| 142 | R8000 | 3 | RS6 |
| 143 | TIETISynapse | 3 | B-2 Mini, B-2 Spirit |
| 144 | V900 | 3 | K61 |
| 145 | Veil80 | 3 | Veil80 |
| 146 | WK | 3 | W-87, W-87 WAP |
| 147 | 江湾 | 3 | HE75, yzw_sk98 |
| 148 | 泰亿 | 3 | APOLLO61 V2, M68, VOYAGER68 |
| 149 | 米乐 | 3 | RAVANA, RAVANA PRO |
| 150 | 雷神 | 3 | 雷神KC3068 |
| 151 | 100 | 2 | 100 |
| 152 | 9ZPROZGHOSTGamingTool | 2 | Z Ghost |
| 153 | A75 | 2 | A75 |
| 154 | acer | 2 | K64 |
| 155 | Agon | 2 | AGK-800 |
| 156 | Ainbell | 2 | Base 99 |
| 157 | AngryMioo | 2 | DR001 |
| 158 | AQUA66 | 2 | AQUA66 |
| 159 | AQUA67 | 2 | AQUA67 |
| 160 | ASA | 2 | SCORE |
| 161 | BIANFUQISHI | 2 | BK75 |
| 162 | BlitzwolfKB3 | 2 | BW-KB3 |
| 163 | CosmicByteAtlasMouse | 2 | Cosmic Byte ATLAS |
| 164 | COX | 2 | COLA98 |
| 165 | CUBKEY | 2 | C88 |
| 166 | DAXAM84XSOFTWAR | 2 | DAXA M84X |
| 167 | DEKAYELE75 | 2 | DEKAY ELE |
| 168 | DELUX | 2 | RT S1, RTS1 V2 |
| 169 | DOUYU | 2 | DKW150 |
| 170 | DryMartini | 2 | DM081 |
| 171 | ENZOPLAY | 2 | ENZO6081X |
| 172 | EWEADNX99 | 2 | EWEADN X99 |
| 173 | FANCY81 | 2 | FANCY81 |
| 174 | FEK | 2 | FEK75S |
| 175 | FG87 | 2 | FG87 |
| 176 | Fiveant | 2 | V1, X9 |
| 177 | Fuhlen | 2 | H75s |
| 178 | GG82GSuite | 2 | GG82G |
| 179 | GGVULTURESuite | 2 | GG Vulture Suite |
| 180 | GHOSTBK68 | 2 | GHOST BK68 |
| 181 | GHOSTBLADEEG001 | 2 | EG001 |
| 182 | GITOPER | 2 | G2 MINI |
| 183 | GTAKApp | 2 | GTAK 001 |
| 184 | HEAVYSHELL67 | 2 | RS6 |
| 185 | HH68 | 2 | HH68 |
| 186 | ICHUAN | 2 | YC75 |
| 187 | iRocks | 2 | K104H, K104H Magnetic |
| 188 | K3 | 2 | K3, MK20-75 |
| 189 | KB1916Driver | 2 | KB1916 |
| 190 | Keyboard3 | 2 | KF68 |
| 191 | Keychron | 2 | Q1 HE |
| 192 | keyxgsul | 2 | K61 |
| 193 | KFC83 | 2 | NFKEY-83 |
| 194 | KiiP | 2 | Y87 |
| 195 | KM250 | 2 | KM250 |
| 196 | Koodo | 2 | Solar KS-08 |
| 197 | KUSkillKorp | 2 | KU SkillKorp |
| 198 | LBM5PROMax | 2 | M5PRO Max |
| 199 | LipingTech | 2 | MK108L |
| 200 | Mambasnake | 2 | X60HE |
| 201 | MCKB108 | 2 | MC KB108 |
| 202 | MECA6XPLUS | 2 | MECA 6X PLUS |
| 203 | MECHLITENANOKeyboard | 2 | GKB610R BT |
| 204 | MECHREVO | 2 | M750 |
| 205 | MINISFORUM | 2 | MKB i83 |
| 206 | miV82 | 2 | mi-V82 |
| 207 | Mobifice | 2 | K202S |
| 208 | MONARCHGEAR | 2 | NEMESIS |
| 209 | Monka | 2 | AE80 |
| 210 | MotoSpeed | 2 | SK81 |
| 211 | MOW800 | 2 | MOW800 |
| 212 | NAE | 2 | BRICK87 |
| 213 | Nitafxhu | 2 | NT61, NT63 |
| 214 | NIX | 2 | OME-119 |
| 215 | NyfterUG | 2 | Nyf HE 82K |
| 216 | NYXI | 2 | CA01 |
| 217 | PC423A | 2 | PC423A |
| 218 | PISEN品胜 | 2 | NJ-S98 |
| 219 | PK02KEYBOARD | 2 | PK02 KEYBOARD |
| 220 | ProjectR | 2 | BTS-MKB-A-109 |
| 221 | Q98 | 2 | Q98 |
| 222 | QWERTYKEY | 2 | QK100 |
| 223 | QwertyKeyRomania | 2 | QK75 |
| 224 | RAKKFinetuner | 2 | RAKK HANAN |
| 225 | RAKKHANANUltra | 2 | RAKK HANAN Ultra |
| 226 | RASOUL | 2 | NK751 |
| 227 | RebelN | 2 | RN1 |
| 228 | Redbean | 2 | A1-82 |
| 229 | ROCKETEER | 2 | ROCKETEER 80 |
| 230 | RS6 | 2 | RS6 |
| 231 | SADESKATANASK898 | 2 | SA-KATANA |
| 232 | SEENDAKGU-501 | 2 | KGU-501 |
| 233 | SOUNIX | 2 | X75, X76 |
| 234 | STOGA | 2 | MK68 |
| 235 | strayfe | 2 | MK610, RxD 60% HE |
| 236 | TAIDU | 2 | TSG608TI |
| 237 | TFEsports | 2 | TF-GK01 |
| 238 | TITANHUB | 2 | TITAN60, TITAN68HE |
| 239 | TyphoonUltimateCBKB | 2 | TYBU987X43 |
| 240 | vortexSeries_ty | 2 | GT-6, GT-8 |
| 241 | VTER | 2 | VTER K75 |
| 242 | WIZMAX | 2 | W85 TKL |
| 243 | WOMIER | 2 | Womier SK75 HE |
| 244 | XENICS | 2 | MASTER9 |
| 245 | YESBASE | 2 | XG1 |
| 246 | ZEBGAMING | 2 | ZMNINJA200 |
| 247 | ZENITHPROSoftware | 2 | ZENITH PRO |
| 248 | ZENT | 2 | ZENT75 |
| 249 | ZHIYOUZHE | 2 | A75 Keyboard |
| 250 | ZSeries | 2 | Noir Z1, Noir Z2 |
| 251 | 一号店 | 2 | FT98 |
| 252 | 京东京造 | 2 | G96 |
| 253 | 明灿电子 | 2 | KU103 HALL |
| 254 | 机械师CK600 | 2 | CK600 |
| 255 | 红龙M94PRO | 2 | M94 PRO |
| 256 | 雷神ONCE81 | 2 | ONCE81 |
| 257 | ABM | 1 | ABM307 |
| 258 | AIM1Keys | 1 | MATATAKI |
| 259 | Anubiskeyboard | 1 | Anubis |
| 260 | Aocean | 1 | K-706RU |
| 261 | Carnival | 1 | RAVANA |
| 262 | CK88BT | 1 | CK88BT |
| 263 | crossfire | 1 | MK3108 |
| 264 | DAGK6064V2 | 1 | DAGK 6064V2 |
| 265 | DIGITAL | 1 | MECA 6 PLUS |
| 266 | EKSA | 1 | EK3000 |
| 267 | EVOKEYS | 1 | EvoKeys 82 |
| 268 | GIKE | 1 | GIKE S87 |
| 269 | Hator | 1 | Skyfall Wrls |
| 270 | Hatsiu | 1 | Hatsiu |
| 271 | HolyTom | 1 | Tom980-CP |
| 272 | HYEKYU | 1 | HYEKYU |
| 273 | IPI | 1 | CRYST75 |
| 274 | IQUNIX | 1 | OG80 |
| 275 | JETWELL | 1 | GMK-68 |
| 276 | KEY3Edit | 1 | ATWO KEY 3 |
| 277 | Keymaster | 1 | KY-MK98 |
| 278 | kindlestarhall | 1 | Orion |
| 279 | KRUXAtax65 | 1 | Krux Atax65% |
| 280 | KRUXAtax65Wireless | 1 | Krux Atax65% Wireless |
| 281 | LIGHTMODE | 1 | LIGHTMODE 68 |
| 282 | MARVOKeyboard | 1 | KG979G |
| 283 | MatriX | 1 | RS1 |
| 284 | memo | 1 | ZH02 |
| 285 | MICROPACK | 1 | K-68M |
| 286 | MoLong | 1 | ML-980 |
| 287 | NiceboyORYX | 1 | Niceboy |
| 288 | Noir | 1 | OLV75 |
| 289 | OnikumakeyboardG30 | 1 | G30 |
| 290 | Pegasum | 1 | Teclado KAI |
| 291 | PIVA | 1 | GS200 |
| 292 | protoarc | 1 | GK301 |
| 293 | QQfamily | 1 | QK700 |
| 294 | RedThunder | 1 | K84 |
| 295 | Revenger | 1 | TE-BKL001 |
| 296 | ROGUE | 1 | ROGUE |
| 297 | SADES | 1 | SADES KUNAI |
| 298 | Smartduck | 1 | XS61K |
| 299 | Syntech | 1 | G68HE |
| 300 | TimelessHE | 1 | Timeless HE |
| 301 | TyphoonProKeyboard | 1 | TYMK922 |
| 302 | VirgoRGB | 1 | Virgo RGB |
| 303 | vortexSeries | 1 | VX6 |
| 304 | Zion | 1 | ZEN67 |
| 305 | 微技 | 1 | EK387W |
| 306 | 星际堡垒 | 1 | MAGNET |
| 307 | 泰亿SK1 | 1 | SK1 |
| 308 | 狂麟 | 1 | 狂麟68 |
| 309 | 若风电竞 | 1 | NK100 |
| 310 | 跬步 | 1 | 跬步61 |
| 311 | 阿比特 | 1 | X90三模 |
| 312 | 韬迪 | 1 | G68 |

## Device Statistics
- **Total device profiles:** 2909
- **Keyboards:** 2668
- **Mice:** 223
- **Dongles:** 16
- **Audio:** 2
- **Distinct model names:** 1321
- **Unique brands/companies:** 312
- **featureReportByteLength: 65** in every profile that sets it (2888 of 2909; 64-byte HID feature reports + report ID)
- **Common VID:** 0x3151 (12625) = ShenZhen RongYuan (2257 of 2909 profiles)
