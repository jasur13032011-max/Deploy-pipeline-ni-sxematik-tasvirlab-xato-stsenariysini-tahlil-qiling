# Deploy-pipeline-ni-sxematik-tasvirlab-xato-stsenariysini-tahlil-qiling
**deploy-frontend.yml va deploy-backend.yml workflow'larida har bir qadam xato qaytarsa (exit code != 0), set -euo pipefail, BatchMode=yes, if-no-files-found: error va needs: build tufayli jarayon darhol to‘xtaydi, workflow qizil (Failed) holatga o‘tadi va GitHub Actions jamoaga muvaffaqiyatsizlik signali beradi.

Pipeline oqimi (sxematik ko‘rinish)
Frontend pipeline (deploy-frontend.yml):

build job: Checkout -> Setup Node.js -> npm ci & npm run build -> Verify build output -> Upload artifact (frontend-dist).

deploy job (needs: build): Download artifact -> Verify downloaded artifact -> mktemp kalit & ssh-keyscan -> rsync -avz --delete -> trap vaqtinchalik kalitni tozalaydi.

Backend pipeline (deploy-backend.yml):

deploy job: Checkout -> mktemp SSH kaliti & known_hosts -> SSH orqali serverga ulanish -> kodni yangilash / build qilish (git pull yoki docker compose build / npm ci) -> sudo -n systemctl restart <service> va systemctl is-active <service> tekshiruvi -> trap kalitni o‘chiradi.

deploy-frontend.yml — ketma-ket step'lar va xato tahlili
Checkout repository (actions/checkout@v4):

Nima ishdan chiqishi mumkin: Repozitoriyga kirish huquqi yoki branch/commit topilmasa.

Qanday aniqlanadi: actions/checkout step'i xato qaytarib build job'ni qizil qiladi; needs: build sabab deploy ishga tushmaydi.

Set up Node.js (actions/setup-node@v4):

Nima ishdan chiqishi mumkin: Ko‘rsatilgan Node versiyasi yoki cache-dependency-path (frontend/package-lock.json) topilmasa.

Qanday aniqlanadi: setup-node step'i xato kodi qaytaradi va workflow to‘xtaydi.

Install dependencies and build frontend (npm ci && npm run build):

Nima ishdan chiqishi mumkin: package-lock.json sinxron bo‘lmasa, npm ci tarmoq/paket xatosi bersa yoki TypeScript/bundler build'da sintaksis xatosi chiqsa.

Qanday aniqlanadi: set -euo pipefail yoqilgani uchun npm ci yoki npm run build ning har qanday nol bo‘lmagan exit kodi step'ni darhol yiqitadi.

Verify build output is non-empty:

Nima ishdan chiqishi mumkin: Build papkasi (frontend/dist) yaratilmasa yoki papka mutlaqo bo‘sh bo‘lsa (index.html yoki bundle fayllar yo‘q bo‘lsa).

Qanday aniqlanadi: Verify build output is non-empty step'idagi [ ! -d "$BUILD_DIR" ] va find "$BUILD_DIR" -mindepth 1 -print -quit tekshiruvlari exit 1 qaytarib, artifact yuklanmasdan oldin job'ni to‘xtatadi.

Upload frontend build artifact (actions/upload-artifact@v4):

Nima ishdan chiqishi mumkin: Fayllar topilmasa yoki upload jarayonida uzilish bo‘lsa.

Qanday aniqlanadi: if-no-files-found: error va upload xatosi step'ni muvaffaqiyatsiz yakunlaydi.

Download frontend build artifact (actions/download-artifact@v4 in deploy):

Nima ishdan chiqishi mumkin: Artifact nomi (frontend-dist) mos kelmasa yoki artifact muddati/yuklashda xato bo‘lsa.

Qanday aniqlanadi: download-artifact step'i xato qaytarib deploy job'ni qizil qiladi.

Verify downloaded artifact is non-empty (in deploy):

Nima ishdan chiqishi mumkin: Yuklab olingan dist-artifact papkasi bo‘sh bo‘lsa.

Qanday aniqlanadi: find dist-artifact -mindepth 1 -print -quit bo‘sh qaytganda step exit 1 bilan to‘xtaydi.

Deploy artifact over SSH and rsync (mktemp, ssh-keyscan, rsync):

Nima ishdan chiqishi mumkin: SSH_PRIVATE_KEY / SSH_HOST / SSH_USER noto‘g‘ri bo‘lsa, ssh-keyscan hostga ulanolmasa, BatchMode=yes parol so‘rashga urinishni bloklasa yoki serverdagi $REMOTE_DIR da permission denied / bo‘sh joy yetishmasligi yuz bersa.

Qanday aniqlanadi: set -euo pipefail, BatchMode=yes va rsync ning nol bo‘lmagan exit kodi step'ni yiqitadi; trap 'rm -f "$KEY_FILE"' EXIT esa xato bo‘lsa ham vaqtinchalik kalit faylini o‘chiradi.

deploy-backend.yml — ketma-ket step'lar va xato tahlili
Checkout repository (actions/checkout@v4):

Nima ishdan chiqishi mumkin: Kodni olishda auth yoki tarmoq xatosi yuz bersa.

Qanday aniqlanadi: actions/checkout nol bo‘lmagan kod qaytarib workflow'ni qizil qiladi.

Prepare SSH key and known_hosts (mktemp, trap, ssh-keyscan):

Nima ishdan chiqishi mumkin: SSH_PRIVATE_KEY bo‘sh/buzilgan bo‘lsa yoki SSH_HOST porti/DNS ochiq bo‘lmasa.

Qanday aniqlanadi: ssh-keyscan yoki kalit yozishda xato chiqsa (set -euo pipefail), step to‘xtaydi va trap kalitni tozalaydi.

Connect over SSH and sync backend code (ssh -o BatchMode=yes):

Nima ishdan chiqishi mumkin: SSH kaliti noto‘g‘ri bo‘lsa, authorized_keys da kalit bo‘lmasa, SSH_USER noto‘g‘ri bo‘lsa yoki serverda git pull / fayl nusxalashda konflikt/ruxsat xatosi chiqsa.

Qanday aniqlanadi: BatchMode=yes interaktiv autentifikatsiyaga yo‘l qo‘ymaydi; masofaviy shell'da set -e / set -euo pipefail va ssh ning qaytgan exit kodi step'ni muvaffaqiyatsiz qiladi.

Build / install backend dependencies or image:

Nima ishdan chiqishi mumkin: Bog‘liqliklar o‘rnatilmasa, kompilyatsiya/build xato bersa yoki docker compose build / docker compose up -d da image/konteyner xatosi chiqsa.

Qanday aniqlanadi: Build yoki docker compose buyrug‘i 0 dan farqli exit kod qaytarsa, SSH sessiya xato bilan tugaydi va GitHub Actions step'ni qizil belgilaydi.

Restart and verify systemd service (sudo -n systemctl restart ..., systemctl is-active ...):

Nima ishdan chiqishi mumkin: systemctl servis nomi topilmasa (Unit ... not found), /etc/sudoers.d/ da NOPASSWD ruxsati noto‘g‘ri sozlangani sabab sudo -n parol so‘rashga majbur bo‘lsa yoki servis ishga tushib tezda failed/activating holatga o‘tib ketsa.

Qanday aniqlanadi: sudo -n parolsiz bajarilmasa xato qaytaradi; systemctl restart xato bersa yoki systemctl is-active <service> active o‘rniga failed/inactive qaytarib exit != 0 bersa, step va butun workflow qizil bo‘ladi.

rsync'dagi oxirgi slash (/) ning ahamiyati
rsync da manba (source) yo‘lining oxirida / bo‘lishi katalogning o‘zini ko‘chirish bilan katalog ichidagi tarkibni ko‘chirish o‘rtasidagi farqni belgilaydi:

dist-artifact/ (oxirida / bor): dist-artifact katalogi ichidagi fayl va papkalar $REMOTE_DIR/ ichiga ko‘chiriladi.

Misol: Agar dist-artifact/index.html mavjud bo‘lsa va REMOTE_DIR=/var/www/frontend bo‘lsa, rsync -avz --delete dist-artifact/ user@host:/var/www/frontend/ natijasida fayl /var/www/frontend/index.html bo‘lib tushadi.

dist-artifact (oxirida / yo‘q): dist-artifact katalogining o‘zi ichki katalog sifatida ko‘chiriladi.

Misol: Xuddi shu holatda rsync -avz --delete dist-artifact user@host:/var/www/frontend/ buyrug‘i faylni /var/www/frontend/dist-artifact/index.html ga joylashtiradi — natijada Nginx /var/www/frontend/index.html ni topa olmaydi.**
