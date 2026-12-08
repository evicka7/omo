# GastroFlow

Responzivní demonstrační aplikace pro řízení firemních gastro akcí: od klientské poptávky a nabídky přes zálohu, sklad a realizaci až po vyúčtování a zpětnou vazbu.

## Spuštění

Protože aplikace používá JavaScriptové moduly, spusťte ji přes lokální HTTP server. V kořenové složce projektu:

```powershell
python -m http.server 8080
```

Otevřete `http://localhost:8080`. Data se ukládají do `localStorage` tohoto prohlížeče. Demo roli lze změnit ve spodní části navigace; zákaznický portál je ukázkově přihlášený za Acme s.r.o. a zobrazuje pouze její zakázky.

## Demo role

- **Manažer / Provozní:** poptávky, nabídky, kalendář, klienti, finance a ruční evidence hotovosti.
- **Skladník:** návrhy nákupů, odeslání objednávky dodavateli a evidence příjemky.
- **Šéfkuchař:** kontrola norem receptur, dostupnosti surovin a předání přípravy do servisu.
- **Číšník:** přehled připravených akcí a dokončení servisu.
- **Klient:** vlastní poptávky, potvrzení/odmítnutí nabídky, demo úhrady a dotazník zpětné vazby.

## Struktura

- `index.html` – vstupní dokument aplikace.
- `src/app.js` – obrazovky, role, workflow a demo data.
- `src/styles.css` – responzivní vzhled pro desktop i mobil.
- `instruction.txt` – funkční a procesní zadání.

## Omezení prototypu

Jde o frontendový prototyp. Přepnutí role simuluje oprávnění pouze v rozhraní; pro produkční použití jsou nutné serverové účty, autorizace na API, databáze a auditní log. Platby, PDF, e-mail, časovače, skladové transakce a dostupnost termínů nejsou napojeny na externí služby ani garantovány serverem. Neukládejte sem skutečné osobní ani platební údaje.
