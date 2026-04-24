# Readsy – Mobilalkalmazás Dokumentáció

## 1\. Projekt Áttekintés

A **Readsy** egy modern könyvszkennelő és gyűjteménykezelő alkalmazás. Az alkalmazás lehetővé teszi a felhasználók számára, hogy vonalkód alapján rögzítsék könyveiket, felfedezzenek újdonságokat és kezeljék saját könyvtárukat.

  * **Platform:** iOS (nem tesztelt ebben környezetben és nem készült hivatalos build IOS-hez) és Android (Expo SDK 52)
  * **Fő technológiák:** React Native, Expo Router, Supertokens (Auth), Google Sign-in.
  * **Fejlesztés során fontos tool-ok:** Zrok, Grok Tunnel-ek a Képekhez és a Backendhez. (⚠️ a linkeket meg kell változtatni ha saját magad indítod a backend-et és az S3-mat mert azok statikusan hard code-oltak.)


## 2\. Fontos Linkek és Erőforrások

> Ebben a szekcióban találhatók a legfrissebb munkavégzéshez szükséges hivatkozások.

  * **Legutolsó Preview Build:** [👉 Kattints az Expo Build megnyitásához](https://expo.dev/accounts/hdmi/projects/readsy/builds/59f92a13-6d33-476f-9e8e-9e0355971ec9)
  * **User Story Dokumentáció:** [📑 User Stories megnyitása](https://github.com/20HDMI04/End-Term-Project/blob/main/documentation/mobile_user_story.md)
  * **Tesztelési Napló (Google Docs):** [📊 Tesztelési Napló megnyitása](https://docs.google.com/document/d/1dGrlpvxJyoBXVcqid5-Mm6JoH1AYZsK0qq6BtVD7Jtg/edit?usp=sharing)
  * **Design (UI/UX):** [🎨 Figma Design lap](https://www.figma.com/design/4agkxjFw9GtK16Cn7wt5GA/Readsy-Logo-and-Typography-Ideas?node-id=37-41&t=ha0xu4n2jE6ly7uT-1)
  * **Setup:** [🛠️ Bővebben a Setupról](https://github.com/20HDMI04/End-Term-Project/blob/main/SETUP.md)
  * **Fejlesztői környezet (Environment):** `.env` fájlok nincsenek hanem az expo-ban kell megadni a környezeti változókat
  * **Felhasználói Dokumentáció:** [📄 Bővebben](https://docs.google.com/document/d/10yWA0xI9P1a02gN2lvECFQCFOgvT84zun5xRh68q51w/edit?usp=sharing)


### 📦 Főbb Függőségek

  * **Hitelesítés:** `supertokens-react-native` és `google-signin`.
  * **Navigáció:** `expo-router` (File-based routing).
  * **Adattárolás:** `expo-secure-store` a tokeneknek és `async-storage` a gyorsítótárnak.
  * **Kamera:** `expo-camera` a könyv vonalkódok beolvasásához.
  * **UI:** `lottie-react-native` animációk és `expo-font` (Modern No. 20 regular font).


## 3\. Funkcionális Specifikáció (User Stories alapján)

Az alkalmazás fájlstruktúrája alapján a következő fő modulok érhetők el:

| Modul | Funkció leírása | Kulcsfontosságú elemek |
| :--- | :--- | :--- |
| **Auth** | Bejelentkezés és regisztráció. | Google Sign-in, Supertokens integráció. |
| **Explore** | Új könyvek felfedezése. | Keresőmező, ajánlók. |
| **Collections** | Saját könyvtár kezelése. | Listázás, kategóriák, mentett könyvek. |
| **Search** | Könyvek keresése és szkennelése. | **Kamera (Barcode scan)**, manuális keresés. |
| **Settings** | Felhasználói beállítások. | Profilkép (Image Picker), kijelentkezés. |


