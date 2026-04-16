# 🗄️ Adatbázis Dokumentáció

Ez az oldal a projekt adatmodelljét, az entitások közötti kapcsolatokat és az adatbázis-infrastruktúrát mutatja be a Prisma séma alapján.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/7ef95e5a-855a-40bb-ab70-1971a1c221ca" />

## 🏛️ Infrastruktúra
A projekt **PostgreSQL** adatbázist használ, amelyet **Prisma ORM** segítségével kezelünk. A fejlesztői környezetben két különálló adatbázis példány fut (a Docker Compose konfiguráció alapján):

1.  **Main App Database (`db_prisma`):** Itt tárolódnak az üzleti adatok (felhasználók, könyvek, értékelések).
    * **Port:** `5432`
    * **Image:** `postgres:latest`
2.  **Auth Database (`db`):** Kizárólag a Supertokens hitelesítési adataihoz fenntartott példány.
    * **Port:** `5431`


## 🗺️ Entity Relationship (ER) Áttekintés

A rendszer három fő pillére a **User**, a **Book** és az **Author**. Ezeket számos kapcsolótábla köti össze a rugalmas adatkezelés érdekében.

### Fő Entitások

#### 👤 User (Felhasználó)
A felhasználói profilokat tárolja. Az `id` a Supertokens hitelesítési rendszeréből érkezik.
- **Profil:** Kezeli a profilképek URL-jeit és az S3 tárolóhoz tartozó kulcsokat (`smallerProfilePicKey`, `biggerProfilePicKey`).
- **Időbélyegek:** Automatikus `createdAt` és `updatedAt` kezelés.

#### 📚 Book (Könyv)
A rendszer központi eleme, amely minden releváns metaadatot tárol.
- **Külső azonosítók:** `googleBookId` és `openLibraryId` az adatok szinkronizálásához.
- **Média:** Borítóképek URL-jei és S3 elérési kulcsai.
- **Statisztika:** 1:1 kapcsolat a `BookStatistics` táblával.

#### ✍️ Author (Szerző)
- **Metaadatok:** Életrajz (`Text` típus a hosszú leírásokhoz), nemzetiség, születési dátum.
- **ApproveStatus:** Logikai mező az adminisztrátori jóváhagyáshoz.



## 📑 Adattábla Részletek

### Kapcsolótáblák (Many-to-Many)
A projekt explicit kapcsolótáblákat használ a bonyolultabb viszonyok leírására:

| Tábla | Leírás | Kapcsolt mezők |
| :--- | :--- | :--- |
| **BookGenres** | Könyvek kategorizálása műfajokba. | `bookId`, `genreId` |
| **FavoriteBook** | A felhasználók által kedvencnek jelölt könyvek. | `userId`, `bookId` |
| **FavoriteAuthor** | A felhasználók által követett/kedvelt szerzők. | `userId`, `authorId` |
| **FavoriteGenre** | A felhasználó érdeklődési köre (műfajok). | `userId`, `genreId` |
| **CommentLike** | Kommentekre érkezett lájkok/szavazatok. | `userId`, `commentId` |

### Interakciók és Metrikák
- **Rating:** Felhasználói pontszámok. Egyedi kulcs a `userId` és `bookId` párosa, így egy felhasználó csak egyszer értékelhet egy könyvet.
- **Comment:** Szöveges vélemények. `cuid()` alapú egyedi azonosítóval a biztonságos URL-kezelésért.
- **BookStatistics:** Gyorsítótárazott adatok (átlagpontszám, olvasók száma, vélemények száma) a teljesítmény javítása érdekében.
- **HaveReadIt:** Az olvasási napló alapja, rögzíti, hogy ki és mikor olvasta el a könyvet.


## 🛠️ Adatbázis Műveletek (Cheat Sheet)

Használd ezeket a parancsokat a fejlesztés során (csak akkor ha az `apps/backend` directory-ban vagy):

**Séma szinkronizálása (Migration nélkül, gyors teszteléshez):**
```bash
npx prisma db push
```

Prisma Studio (Grafikus felület az adatok szerkesztéséhez):
```bash
npx prisma studio
```

Prisma Seedelés (Hogy legyen milyen adattal dolgozni fontos megjegyezni hogy külső api-t használ a seedelés ezért ne használd túl sokszor mert esetleges kitiltással járhat):
```bash
npx prisma db seed
```

Típusok újragenerálása (Séma módosítás után):
```bash
npx prisma generate
```

## 🔒 Integritási szabályok (Delete Rules)
* Cascade: Ha egy User vagy Book törlésre kerül, a hozzá szorosan kapcsolódó rekordok (pl. Rating, Comment, Favorite*) automatikusan törlődnek.
* Restrict: Az Author nem törölhető, amíg legalább egy Book tartozik hozzá a rendszerben, megakadályozva ezzel az árva rekordok kialakulását.

## Backend SQL if you need it because KKK needs it appearantly
[THE FILE](https://github.com/20HDMI04/ReadsyTermlySite/blob/CODE/dump-libraryDb-202604160846.sql)

*Utoljára frissítve `prisma.schema` alapján.* - [Prisma Séma](https://github.com/20HDMI04/End-Term-Project/blob/main/apps/backend/prisma/schema.prisma)