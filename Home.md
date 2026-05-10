
# 🚀 Üdvözlünk a Readsy Wiki oldalán\!

Ez a repo egy modern, nagy teljesítményű **Full-stack Monorepo**, amely a legújabb technológiákat ötvözi a skálázhatóság és a biztonság érdekében. Az architektúra központjában a szeparált felelősségi körök és a felhő-natív fejlesztési élmény állnak.

## 📖 Navigáció

Gyorselérés a legfontosabb szekciókhoz:

  * [Architektúránk](https://github.com/20HDMI04/End-Term-Project/blob/main/documentation/overview.md) – Részletes technikai felépítés és Docker szolgáltatások.
  * [Architektúra Wiki](https://github.com/20HDMI04/End-Term-Project/wiki/R%C3%B6vid-Archtekt%C3%BAra-%C3%81ttekint%C3%A9s) - Kevésbé részletes inkább összefoglaló
  * [Telepítési útmutató](https://github.com/20HDMI04/End-Term-Project/blob/main/SETUP.md) – Hogyan indítsd el a fejlesztői környezetet helyileg.
  * [Adatbázis Dokumentáció](https://github.com/20HDMI04/End-Term-Project/wiki/Adatb%C3%A1zis-Dokument%C3%A1ci%C3%B3)– Prisma modellek és PostgreSQL struktúra.
  * [Backend Dokumentáció](https://20hdmi04.github.io/End-Term-Project/) – Service-ek leírása
  * [Web Felhasználói Dokumentáció](https://docs.google.com/document/d/1xPXkpKp1Xsk4bOHyUZC719hoj2b3AT2Ua-zGemYndo8/edit?usp=sharing)
  * [Mobil Felhasználói Dokumentáció](https://docs.google.com/document/d/10yWA0xI9P1a02gN2lvECFQCFOgvT84zun5xRh68q51w/edit?usp=sharing)


## 🏗️ Főbb modulok

A projekt egy monorepo struktúrát követ, amelyet a **Turborepo** vezérel:

| Elérése | Leírás | Technológia |
| :--- | :--- | :--- |
| `apps/web` | Új, reszponzív felhasználói felület. | React |
| `apps/mobile` | Modern, mobil felhasználói felület. | React Native |
| `apps/backend` | Nagy teljesítményű API és üzleti logika. | NestJS (Fastify), Prisma |
| `apps/backend/prisma` | Közös adatbázis sémák és Prisma kliens. | PostgreSQL, Prisma |
| `apps/backend/auth` | Központi hitelesítési és session kezelő modul. | Supertokens |



## 🛠️ Fejlesztői Környezet & Infrastruktúra

A lokális fejlesztést egy komplex Docker környezet segíti, amely emulálja a felhőalapú szolgáltatásokat:

  * **Adatbázis:** Két különálló PostgreSQL példány (App és Auth).
  * **Hitelesítés:** Supertokens Core szolgáltatás.
  * **Cloud Storage:** LocalStack (S3 emuláció) a fájlfelöltések teszteléséhez.
