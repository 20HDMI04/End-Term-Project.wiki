# 🏗️ Rendszerarchitektúra és Technológiai Stack

Ez a dokumentum összefoglalja az alkalmazás technikai felépítését, a használt szolgáltatásokat és a fejlesztői környezet összetevőit.

## 🗺️ Architektúra Áttekintés
A rendszer egy modern, monorepo alapú felépítést követ, ahol a frontend és a backend szorosan együttműködik, kiegészülve külső hitelesítési és tárolási szolgáltatásokkal.

<img width="1600" style="margin: 0 auto 0 auto" alt="architecture2point0" src="https://github.com/user-attachments/assets/eb5148da-9a85-45f1-994b-e3eddd37f8d4" />

1.  **Frontend (Next.js/React):** A felhasználói felület, amely kommunikál a Backend API-val.
2.  **Backend (NestJS/Fastify):** A szolgáltatás logikai központja.
3.  **Auth (Supertokens):** Dedikált hitelesítési réteg.
4.  **Adatbázisok:** Különálló PostgreSQL példányok az alkalmazás adataihoz és a hitelesítéshez.
5.  **Cloud Native szolgáltatások:** S3 kompatibilis tárolás (LocalStack-en keresztül).

---

## 🛠️ Technológiai Stack

### Core Frameworks & Tools
* **Monorepo Management:** [[Turborepo](https://turbo.build/)](https://turbo.build/) (v2.8.14)
* **Package Manager:** [[pnpm](https://pnpm.io/)](https://pnpm.io/) (v10.30.3)
* **Runtime:** Node.js + [[TypeScript](https://www.typescriptlang.org/)](https://www.typescriptlang.org/) (v5.9.2)
* **Backend Framework:** [[NestJS](https://nestjs.com/)](https://nestjs.com/) v11+ (Fastify alapokon a nagy teljesítményért)
* **Frontend Framework:** [[Next.js](https://nextjs.org/)](https://nextjs.org/) v15+ (React 18.3.1)

### Adatkezelés és Tárolás
* **ORM:** [[Prisma](https://www.prisma.io/)](https://www.prisma.io/) (v6.4.1)
* **Primary Database:** PostgreSQL (v17)
* **File Storage:** AWS S3 (Fejlesztéshez: **LocalStack**)
* **API kliens:** Axios és NestJS Axios modul.

---

## 🐳 Docker Szolgáltatások (Infrastruktúra)

A helyi fejlesztéshez az alábbi konténereket futtatjuk:

| Szolgáltatás | Image | Port | Leírás |
| :--- | :--- | :--- | :--- |
| `db_prisma` | `postgres:latest` | `5432` | Az alkalmazás fő adatbázisa (Prisma ezen dolgozik). |
| `db` | `postgres:latest` | `5431` | Kizárólag a Supertokens hitelesítő adatait tárolja. |
| `supertokens` | `supertokens-postgresql` | `3567` | Az "Auth-as-a-service" réteg, amely kezeli a sessionöket és loginokat. |
| `localstack` | `localstack-persist` | `4566` | Helyi AWS emuláció (S3 és IAM szolgáltatásokhoz). |

---

## 🔐 Hitelesítés és Biztonság
A projekt a **Supertokens**-t használja, amely leválasztja a biztonsági logikát az üzleti logikáról.
* **Munkamenet kezelés:** Cookie-alapú, automatikus token frissítéssel (Refresh Token).
* **Backend integráció:** A NestJS middleware szinten ellenőrzi a Supertokens sessionöket.

---

## 📁 Fájltárolás (S3)
A projekt az `@aws-sdk/client-s3` csomagot használja a fájlok kezelésére. 
* **Local:** A `localstack` konténer emulálja az S3-at.
* **Init:** A `./localstack/init-aws.sh` szkript automatikusan létrehozza a szükséges bucketeket induláskor.

