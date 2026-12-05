<div align="center">

<!-- ═══════════════ BANNER ANIMASI ═══════════════ -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24c6dc&height=260&section=header&text=OmhcSilence%2FBaileys&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=WhatsApp%20Web%20API%20%E2%80%A2%20Enhanced%20Fork&descAlignY=58&descSize=18&stroke=ffffff&strokeWidth=1" width="100%" alt="OmhcSilence/Baileys Banner"/>

<!-- ═══════════════ JUDUL ANIMASI ═══════════════ -->
<a href="https://github.com/OmhcSilence/baileys">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=800&size=34&duration=3000&pause=800&color=24C6DC&center=true&vCenter=true&width=700&height=70&lines=OmhcSilence%2FBaileys;Fast.+Stable.+Powerful.;Built+for+WhatsApp+Bots" alt="Typing Title"/>
</a>

<br/>

<!-- ═══════════════ BADGE & LOGO ═══════════════ -->
<img src="https://img.shields.io/badge/Node.js-18%2B-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/WhatsApp-Baileys-25D366?style=for-the-badge&logo=whatsapp&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-Ready-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge&logo=github&logoColor=white"/>

<br/><br/>

<img src="https://skillicons.dev/icons?i=nodejs,js,ts,github,git,linux,npm&theme=dark" alt="Tech Icons"/>

<br/><br/>

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700" alt="divider"/>

</div>

<br/>

## ✨ Fitur Unggulan

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2500&pause=1000&color=00FF9C&center=true&vCenter=true&width=600&height=50&lines=%E2%9C%85+Fix+Bug+Pairing;%E2%9C%85+Support+RichMessage;%E2%9C%85+Support+stringSplitting;%E2%9C%85+Support+noSelfSync%3A+true;%E2%9C%85+Support+Custom+Pairing" alt="Fitur Animasi"/>

</div>

<br/>

<div align="center">

| 🛠️ Fitur | 📖 Keterangan |
|:---:|:---|
| 🔧 **Fix Bug Pairing** | Perbaikan bug pada proses pairing agar koneksi lebih stabil |
| 💬 **RichMessage** | Dukungan penuh untuk pesan rich (tampilan pesan lebih menarik) |
| ✂️ **stringSplitting** | Dukungan pemecahan string pesan |
| 🔕 **noSelfSync: true** | Opsi untuk menonaktifkan sinkronisasi diri sendiri |
| 🔑 **Custom Pairing** | Pairing code kustom sesuai keinginanmu |

</div>

<br/>

## 📦 Tutorial Instalasi

Tambahkan fork ini pada `package.json` kamu:

```json
{
  "dependencies": {
    "@whiskeysockets/baileys": "github:OmhcSilence/baileys"
  }
}
```

Lalu install dependency:

```bash
npm install
```

Atau langsung lewat terminal:

```bash
npm install @whiskeysockets/baileys@github:OmhcSilence/baileys
```

<br/>

## 🚀 Contoh Penggunaan Singkat

```js
const {
  default: makeWASocket,
  useMultiFileAuthState
} = require('@whiskeysockets/baileys')

async function start() {
  const { state, saveCreds } = await useMultiFileAuthState('session')

  const sock = makeWASocket({
    auth: state,
    printQRInTerminal: false
  })

  sock.ev.on('creds.update', saveCreds)
}

start()
```

<br/>

<div align="center">

<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="700" alt="divider"/>

## 📢 Gabung Channel Resmi

<a href="https://t.me/kiuchan12">
  <img src="https://img.shields.io/badge/Telegram-Join%20Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Channel"/>
</a>
&nbsp;&nbsp;
<a href="https://YouTube.com/@Rriztthc">
  <img src="https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube Channel"/>
</a>

<br/><br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3500&pause=1000&color=A78BFA&center=true&vCenter=true&width=500&height=40&lines=Terima+kasih+sudah+menggunakan+Baileys+ini+%F0%9F%92%99;Jangan+lupa+kasih+%E2%AD%90+di+repo+ini!" alt="Footer Typing"/>

<!-- ═══════════════ FOOTER ANIMASI ═══════════════ -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24c6dc,50:302b63,100:0f0c29&height=140&section=footer&animation=fadeIn" width="100%" alt="Footer"/>

</div>
