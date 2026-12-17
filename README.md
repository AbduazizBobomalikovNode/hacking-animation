<div align="center">

# Hacking Animation — Cyber Terminal

📖 **Batafsil maqola (o'zbekcha):** [Hacking Animation: ish stoli ustida suzib turadigan shaffof terminal](https://blog.abdusoft.uz/hacking-animation-electron-shaffof-oyna)

**Ish stoli ustida suzib turadigan, ramkasiz va shaffof "kiber-terminal" animatsiyasi. Electron'da yozilgan.**

[![CI](https://github.com/AbduazizBobomalikovNode/hacking-animation/actions/workflows/ci.yml/badge.svg)](https://github.com/AbduazizBobomalikovNode/hacking-animation/actions/workflows/ci.yml)
![Electron](https://img.shields.io/badge/Electron-27-47848F?logo=electron&logoColor=white)
![Platforms](https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-supported-2dd050)
![Offline](https://img.shields.io/badge/internet-kerak%20emas-ff7b00)
[![License: MIT](https://img.shields.io/badge/license-MIT-7bdec7)](LICENSE)

<img src="docs/media/demo.gif" alt="Hacking Animation ishlayotgan holati: aylanayotgan halqalar, o'zgarib turgan raqamlar va ustunlar" width="800">

[Ko'rinish](#korinish) · [Ishga tushirish](#ishga-tushirish) · [Boshqaruv](#boshqaruv) · [Build](#build) · [Sozlash](#sozlash) · [Sahifa](https://abduazizbobomalikovnode.github.io/hacking-animation/)

</div>

---

## Ko'rinish

<div align="center">
<img src="docs/media/screenshot.png" alt="Bitta kadr: markazda 3D halqa, chapda raqam ustunlari, o'ngda soat va sana" width="640">
</div>

Hammasi HTML va CSS'da chiziladi, WebGL yoki canvas ishlatilmaydi:

| Element | Qanday ishlaydi |
|---|---|
| Markazdagi halqa | CSS `perspective`, `rotateX` va `rotateY` keyframe'lari bilan 3D'da tebranadi |
| Raqam ustunlari | jQuery har 100 ms'da tasodifiy raqam yozadi |
| Soat va sana | Har 100 ms'da tasodifiy vaqt va yil chiqadi (ataylab, "hack" effekti uchun) |
| Ustunlar va pastki panel | Har 500 ms'da kengligi o'zgaradi, yorug'lik bo'ylab yuguradi |

Oyna shaffof (`transparent: true`), shuning uchun animatsiya ish stoli yoki boshqa oynalar ustida turgandek ko'rinadi. Yuqoridagi kadrlar qora fonda olingan.

## Ishga tushirish

Kerak: **Node.js 18+** (CI 20.x'da tekshiradi) va npm.

```bash
git clone https://github.com/AbduazizBobomalikovNode/hacking-animation.git
cd hacking-animation
npm ci
npm start
```

Animatsiya ekranning ustida paydo bo'ladi. Ichki fayllarning hammasi lokal (jQuery ham `dist/vendor/` da), internet kerak emas.

## Boshqaruv

Oyna ataylab "ko'rinmas" qilib sozlangan:

- ramkasiz va doim tepada (`frame: false`, `alwaysOnTop: true`)
- taskbar'da ko'rinmaydi (`skipTaskbar: true`), macOS'da Dock'dan ham yashiriladi
- fokus olmaydi va oddiy usulda yopilmaydi (`focusable: false`, `closable: false`)

Shuning uchun dasturdan chiqishning yagona yo'li — global tugma:

| Tugma | Amal |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> (macOS: <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd>) | Dasturdan chiqish. Oyna fokusda bo'lmasa ham ishlaydi |

> [!NOTE]
> Agar boshqa dastur bu tugmani band qilgan bo'lsa, terminalga ogohlantirish chiqadi. Unda dasturni Task Manager (yoki `kill`) orqali yoping.
> Dastur Task Manager'dan **yashirmaydi** — jarayon u yerda `electron` / `Hacking Animation` nomi bilan ko'rinadi.

## Build

[electron-builder](https://www.electron.build/) bilan:

```bash
npm run dist          # joriy OS uchun, nashr qilmasdan
npm run build-win     # Windows: NSIS installer + portable .exe
npm run build-mac     # macOS: .dmg
npm run build-linux   # Linux: AppImage
```

Natija `build/` papkasiga tushadi. `npm run clean` faqat `build/` ni o'chiradi.

> [!TIP]
> Windows'da `Cannot create symbolic link: A required privilege is not held` xatosi chiqsa, Developer Mode'ni yoqing yoki terminalni administrator sifatida oching. Bu electron-builder'ning imzo vositalari keshi bilan bog'liq, loyihaning kodi bilan emas.

Ikonka hozircha yo'q, shuning uchun electron-builder o'zining standart ikonkasini qo'yadi.

## Sozlash

Ranglar `dist/style.css` dagi CSS o'zgaruvchilarida:

```css
:root {
    --primary-color: #ff7b00;           /* to'q sariq: ustunlar, panel */
    --secondary-color: #2dd050;         /* yashil: raqamlar */
    --accent-color: rgb(76, 225, 91);
    --border-color: #7bdec7;            /* ramka chiziqlari */
    --text-color: #26ff00;              /* matn */
    --shadow-color: rgb(40, 177, 113);  /* nur effekti */
}
```

Animatsiya tezligi `dist/style.css` dagi `animation` davomiyliklarida va `dist/script.js` dagi `setInterval` oraliqlarida (100 ms / 500 ms).

## Loyiha tuzilishi

```
hacking-animation/
├── main.js                  # Electron main process: oyna sozlamalari, global chiqish tugmasi
├── dist/                    # Frontend manbasi (build natijasi EMAS)
│   ├── index.html
│   ├── script.js            # jQuery animatsiyalari
│   ├── style.css            # 3D transformlar va keyframe'lar
│   └── vendor/jquery-1.7.2.min.js
├── docs/
│   ├── index.html           # GitHub Pages sahifasi
│   └── media/               # README uchun GIF va screenshot
├── .github/workflows/ci.yml # Windows, macOS va Linux'da test + build
└── package.json
```

## Cheklovlar

- Avtomatik testlar yo'q: `npm test` hozircha faqat o'rinbosar. CI asosan `npm ci` va build o'tishini tekshiradi.
- Soat va sana haqiqiy emas, ataylab tasodifiy chiqadi.
- `main.js` da apparat tezlashtirish o'chirilgan (`disableHardwareAcceleration`), shuning uchun animatsiya CPU'da chiziladi.

## Mualliflar va litsenziya

- Animatsiyaning asl HTML/CSS versiyasi: **Umar Farooq** ([@umarcbs](https://github.com/umarcbs)).
- Electron ilovasi, sozlamalar va qo'llab-quvvatlash: **Bobomalikov Abduaziz** ([@AbduazizBobomalikovNode](https://github.com/AbduazizBobomalikovNode)).

[MIT](LICENSE) litsenziyasi ostida. jQuery 1.7.2 ham MIT litsenziyasida.

Hissa qo'shish: [CONTRIBUTING.md](CONTRIBUTING.md) · Xavfsizlik: [SECURITY.md](SECURITY.md) · O'zgarishlar: [CHANGELOG.md](CHANGELOG.md)
