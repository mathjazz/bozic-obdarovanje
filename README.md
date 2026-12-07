# Božično obdarovanje

Družinska stran za dogovor o božičnih darilih. Vsak napiše seznam želja zase do 100 €, nato prevzame darila za druge v skupni vrednosti 100 €.

Stran je statična (GitHub Pages). Želje se shranjujejo v brezplačno bazo Firebase Firestore. Do podatkov pride samo, kdor pozna **družinsko geslo**: iz gesla se izračuna skrivni ključ, pod katerim so podatki v bazi, pravila v bazi pa ne dovolijo izpisa vseh ključev.

## 1. Firebase (enkrat, približno 5 minut)

1. Odpri <https://console.firebase.google.com> in klikni **Create a project**. Google Analytics ni potreben.
2. **Build → Authentication → Get started → Sign-in method → Anonymous → Enable.**
3. **Build → Firestore Database → Create database.** Izberi lokacijo `eur3 (Europe)` in način **production**.
4. V Firestore odpri zavihek **Rules**, prilepi vsebino datoteke `firestore.rules` in klikni **Publish**.
5. **Project settings** (zobnik) → **Your apps** → ikona `</>` (Web) → poljubno ime → **Register app**. Iz prikazanega `firebaseConfig` prepiši vrednosti v datoteko `firebase-config.js`.
6. **Authentication → Settings → Authorized domains → Add domain:** `TVOJE-UPORABNISKO-IME.github.io`.

Vrednosti v `firebase-config.js` niso skrivnost, ker jih Firebase namenja javnim spletnim stranem.

## 2. GitHub Pages

1. Na <https://github.com/new> ustvari repozitorij, na primer `bozic-obdarovanje`.
2. V tej mapi zaženi:
   ```sh
   git remote add origin https://github.com/TVOJE-UPORABNISKO-IME/bozic-obdarovanje.git
   git push -u origin main
   ```
3. Na GitHubu odpri **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
4. Čez minuto je stran na `https://TVOJE-UPORABNISKO-IME.github.io/bozic-obdarovanje/`.

## 3. Prvi vstop

1. Odpri stran in vpiši dolgo družinsko geslo, vsaj 8 znakov. Bolje je stavek, na primer `smreka-pod-snegom-2026`.
2. Stran sporoči, da s tem geslom še ni prostora. Klikni **Ustvari nov družinski prostor**.
3. Povezavo in geslo pošlji družini. Vsak ob prvem obisku vpiše geslo in klikne svoje ime.

Če geslo pozabiš ali ga zamenjaš, je novo geslo nov, prazen prostor. Stari podatki ostanejo v bazi, a do njih prideš samo s starim geslom.

## Datoteke

- `index.html` – celotna aplikacija
- `firebase-config.js` – nastavitve tvojega Firebase projekta
- `firestore.rules` – varnostna pravila baze, ki jih prilepiš v Firebase

## Omejitve

- Kdor pozna geslo, lahko klikne katerokoli ime, tudi tuje. Velja dogovor, da vsak klikne samo svoje.
- Imena družinskih članov so vidna v javni kodi strani na GitHubu, želje pa ne.
