# Skibus Livigno

Mobilní webová aplikace se skibusy v Livignu: odjezdy, mapa linek, plánovač spojů. Funguje offline a umí najít nejbližší zastávku podle GPS.

## Zveřejnění přes GitHub Pages

1. Na GitHubu: **New repository** → název `livigno-skibus` → **Public** → **Create repository**.
2. Na stránce prázdného repozitáře klikni na odkaz **uploading an existing file**, přetáhni všechny soubory z tohoto archivu (ne složku, samotné soubory) a dej **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main**, složka **/ (root)** → **Save**.
4. Za 1–2 minuty je aplikace na `https://TVUJ-UCET.github.io/livigno-skibus/`.

## Na plochu telefonu

- iPhone: otevřít v Safari → Sdílet → Přidat na plochu.
- Android: otevřít v Chrome → ⋮ → Přidat na plochu / Nainstalovat aplikaci.

Po prvním otevření funguje i bez signálu.

## Aktualizace jízdních řádů

Nahraď `index.html` novou verzí a v `sw.js` zvyš číslo verze (`skibus-v1` → `skibus-v2`), aby si telefony stáhly novou verzi.

Data: jízdní řády Silvestri (zima 2026/27), trasy © přispěvatelé OpenStreetMap.
