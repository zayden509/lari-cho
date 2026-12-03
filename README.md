# Lari Cho

Yon jwèt monn ouvè 3D nan yon vil ayisyen, ki mache nan navigatè sou telefòn ak òdinatè.

## Kijan pou jwe

Louvri `index.html` nan yon navigatè, oswa ale sou paj GitHub Pages pwojè a.

- **Telefòn:** pous goch pou mache oswa kondui, glise pous dwat pou gade, bouton MONTE/DESANN pou machin yo.
- **Òdinatè:** WASD pou mache, sourit pou gade, F pou monte/desann, Shift pou kouri, Espas pou sote, H pou klakson.

## Sa ki nan jwèt la

- Vil ak kay koulè, galri, tank dlo, poto kouran, pye kokoye, ak mòn dèyè vil la.
- Komisarya ak blende PNH, blende gri ak pickup lapolis.
- Taptap, sedan ak SUV ou ka kondui.
- Machann, timoun, moun nan lari a, ak yon geto ak gang.
- Misyon livrezon ak lapolis ki kouri dèyè w.

## Mòd anliy

Mòd anliy lan (jwe ak lòt moun, chat, mikwo) mache sèlman lè jwèt la louvri sou claude.ai. Sou GitHub Pages, jwèt la mache pou yon sèl jwè.

## Modèl 3D

Gade [modeles/README.md](modeles/README.md) pou kote pou mete modèl 3D reyalis yo.

## Kijan jwèt la mache (achitekti)

Tout kòd la nan `index.html`, separe an modil ak kòmantè `/* ===== ... ===== */`:

| Modil | Sa l fè |
|---|---|
| **Locomotion** (`playerUpdate`, `LOCO`) | Vitès ak momantòm: akselerasyon, frennen, vire ak inèsi, kouri ak estamina, bese (C), sote ak "coyote time" ak "jump buffer", glise sou mi |
| **Vitals** (`vitals`, `hurt`, `wasted`) | Sante, domaj (machin, gang), rejenerasyon, reaparisyon |
| **Camera** (`placeCam`, `CAM`, `sdamp`) | Kamera twazyèm moun ak resò amòti, kolizyon reyon-bwat, FOV dinamik, souke kamera |
| **HUD** (`hud`, `drawMap`) | Minimap ki vire ak zoom, ba sante/estamina, "prompt" kontekstyèl, vinyèt domaj |
| **Houses & Interiors** (`house`, `katye`) | 4 kay ou ka antre (salon, chanm, kizin), pòt ak charnyè, mi ak kolizyon |
| **Interaction** (`INTER`, `findFocus`) | Yon sèl bouton **E** pou tout bagay: pòt, televizyon, radyo, limyè, frijidè, kabann, machin |
| **Residents** (`residentUpdate`) | Moun ki rete nan kay yo: mache nan chanm yo, louvri pòt, soti, fèmen pòt dèyè yo |

Pou ajoute yon nouvo objè: `INTER.push({house:H, x, z, r:1.2, label:()=>'...', act:()=>{...}})`.

## Kredi

- **Bilding**: "Old building (lowpoly)" ak "Buildings for background" pa Fridqeir; "Concrete block" pa ThomasE (Sketchfab, CC BY 4.0). Teksti yo redui pou telefòn.

- **Polisye 3D a**: [Police 3D Model](https://sketchfab.com/3d-models/police-3d-model-c02d07f380f74bd485a4820f0f5f7541) pa Aayush.Bhattarai (Sketchfab), lisans [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Chanjman: koulè po, inifòm kamouflaj PNH, jilè POLICE, zo (rig) otomatik.

- Modèl 3D blende nwa a: [[Free] Armored Police Vehicle](https://sketchfab.com/3d-models/free-armored-police-vehicle-9aea4465dc974c728b6167eac5ffd22e) pa Roam_Man sou Sketchfab, lisans [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/). Nou redwi tekstil yo pou jwèt la ka mache sou telefòn.
- "Swat Van" pa maregajavier (https://sketchfab.com/maregajavier) — CC BY 4.0 → modeles/swat_van.json
- "Miscellaneous furniture - scaned assets" pa Léonard Doye / Leoskateman (https://sketchfab.com/leoskateman) — CC BY 4.0 → modeles/meb.json
- "Table, Chair, Plastic" pa Mehdi Shahsavan (https://sketchfab.com/ahmagh2e) — CC BY 4.0 → modeles/tab_plastik.json
- "Plastic Chair" pa Jazavac (https://sketchfab.com/Jazavac) — CC BY 4.0 → modeles/chez_plastik.json
- "Amma Chair 01" pa jlva3d (https://sketchfab.com/jlva3d) — CC BY 4.0 → modeles/chez_amma.json
- "Trash / Garbage 002 3D Scan" pa Alben Tan (https://sketchfab.com/albentan2012) — CC BY 4.0 → modeles/fatra_scan.json (redwi)
- "Pile of garbage in low poly" pa vicente betoret ferrero (https://sketchfab.com/deathcow) — CC BY 4.0 → modeles/fatra_lowpoly.json
- "Pile" pa xammurapi88 (https://sketchfab.com/xammurapi88) — CC BY 4.0 → modeles/fatra_pil.json (redwi)
- "Pile of Scrap Metal, tools, rubbish, garbage" pa Cathouse (https://sketchfab.com/Cathouse) — CC BY 4.0 → modeles/fatra_metal.json (redwi)
- "Tires trash heap - low poly from scan" pa boat_dfk (https://sketchfab.com/boat_dfk) — CC BY 4.0 → modeles/kawotchou.json (redwi)
- "Plastic Barrel" pa Mehdi Shahsavan (https://sketchfab.com/ahmagh2e) — CC BY 4.0 → modeles/barik.json (redwi)
- "Pile of Old Tires" pa orphanrtg (https://sketchfab.com/orphanrtg) — CC BY 4.0 → modeles/kawotchou2.json (redwi)
- "Crates and boxes at the back of an Asian store" pa Alben Tan (https://sketchfab.com/albentan2012) — CC BY 4.0 → modeles/kes.json (redwi)
- "Lawn composter box #RCearthday" pa matousekfoto (https://sketchfab.com/matousekfoto) — CC BY 4.0 → modeles/konpos.json (redwi)
- "1987 Nissan Be-1 BK10" pa SIU Car Garage (https://sketchfab.com/Game_mode) — **CC BY-NC 4.0 (pa pou vann)** → modeles/nissan.json
- "Indian Yatri Pratikshalaya 3D Model" pa kinggop134 (https://sketchfab.com/kinggop134) — CC BY 4.0 → modeles/abri.json (estasyon bis)
- "Free Pack – Cozy Living Room" pa PolyOne Studio (https://sketchfab.com/polyone) — CC BY 4.0 → modeles/salon.json
- "Pile of Old Tires" (2) pa orphanrtg (https://sketchfab.com/orphanrtg) — CC BY 4.0 → modeles/kawotchou3.json (redwi)
- "2021 Volkswagen Jetta" pa Ddiaz Design (https://sketchfab.com/ddiaz-design) — **CC BY-NC-SA 4.0 (pa pou vann; si w pataje jwèt la, menm lisans)** → modeles/jetta.json (redwi)
- "Silverado 2020" pa brayaj691 (https://sketchfab.com/brayaj691) — CC BY 4.0 → modeles/silverado.json (redwi)
- "Modern Desk Setup – Game Ready" pa mandeeprao10576 (https://sketchfab.com/mandeeprao10576) — CC BY 4.0 → modeles/biwo.json (redwi)
- "Office Chair" pa projectkaizen (https://sketchfab.com/project_kaizen) — CC BY 4.0 → modeles/chez_biwo.json (redwi)
- "Weapon Pack of 10/100 Part 10" pa OBUR Games (https://sketchfab.com/OburGames) — CC BY 4.0 → modeles/zam.json
- "Helmet Mask Shemagh Pack" pa 00amza (https://sketchfab.com/00amza) — CC BY 4.0 → modeles/kask_pak.json (kas taktik + linèt sèlman; mask zo tèt, Jason ak makak yo pa itilize)
- "balaclava" pa local.yany (https://sketchfab.com/local.yany) — CC BY 4.0 → modeles/kagoul.json (kagoul + demi-mask koupe ladan l)
- "Ukrainian M998 Humvee pickup", "Pickup (ZU-23-2)", "Malaysian Mitsubishi L200" pa 42manako (https://sketchfab.com/42manako) — **CC BY-NC 4.0 (pa pou vann)** → modeles/humvee.json, teknikal.json, l200.json (machin lame; logo Ikrenyen yo kache)
- "Nissan 4x4" pa Futurealiti (https://sketchfab.com/futurealiti) — CC BY 4.0 → modeles/nisan4x4.json (redwi)
- "2022 Toyota Hilux" pa BHP3D (https://sketchfab.com/BHP3D) — CC BY 4.0 → modeles/hilux.json (redwi anpil: 982k → 25k triyang)
- "1978 Chevrolet Blazer K5 Cheyenne" pa Ddiaz Design (https://sketchfab.com/ddiaz-design) — **CC BY-NC-SA 4.0 (pa pou vann; menm lisans si w pataje)** → modeles/blazer.json
