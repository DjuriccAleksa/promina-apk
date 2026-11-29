# Promina Fakture

Desktop aplikacija za izdavanje računa za **Promina MHL**: računi sa PDF-om i štampom, evidencija klijenata i usluga, praćenje uplata, rezervne kopije. Sve radi lokalno na računaru; internet treba samo za preuzimanje i ažuriranja.

Ovaj repozitorijum sadrži samo instalacione fajlove. Izvorni kod je privatan.

## Preuzimanje

1. Otvorite [najnovije izdanje](https://github.com/DjuriccAleksa/promina-apk/releases/latest).
2. Preuzmite **`ProminaFakture-win-Setup.exe`**.
3. Pokrenite ga. Instalacija traje nekoliko sekundi, a aplikacija se pokreće prečicom **Promina Fakture** na radnoj površini ili u Start meniju.

Ostali fajlovi u izdanju (`.nupkg`, `releases.win.json`, `Portable.zip`) služe za automatska ažuriranja; ne treba ih preuzimati.

## Šta je potrebno

- Windows 10 ili Windows 11, 64-bitni.
- Oko 500 MB slobodnog mesta na disku C:.
- Administratorska prava **nisu** potrebna; aplikacija se instalira samo za trenutnog korisnika.
- Ništa drugo ne treba instalirati (.NET je ugrađen u aplikaciju).
- Za štampu: štampač podešen u Windows-u.

## Prvo pokretanje Setup.exe (upozorenje Windows-a)

Instalacioni fajl nije digitalno potpisan, pa Windows može da prikaže plavi prozor **"Windows je zaštitio vaš računar"** (Windows protected your PC):

1. Kliknite **"Više informacija"** (More info), link ispod teksta.
2. Kliknite **"Ipak pokreni"** (Run anyway).

Pregledač može pri preuzimanju da kaže da se fajl "ne preuzima često"; izaberite "Zadrži".

Na Windows 11, ako je uključen **Smart App Control** (Bezbednost u sistemu Windows > Kontrola aplikacija i pregledača), instalacija može biti blokirana bez dugmeta "Ipak pokreni". U tom slučaju javite se pre bilo kakve izmene podešavanja.

## Posle instalacije

- **Prvo pokretanje:** čarobnjak traži podatke firme (naziv, adresa, PIB, tekući račun, sledeći broj računa).
- **Prelazak sa starog računara:** u prvom koraku čarobnjaka izaberite **"Vrati podatke iz kopije"** i rezervnu kopiju (`.db` fajl) sa starog računara.
- **Pomoć:** taster **F1** ili dugme "Pomoć" u aplikaciji; znak **(?)** pored polja objašnjava to polje.

## Ažuriranja

Aplikacija pri svakom pokretanju sama proverava da li postoji nova verzija i preuzme je u pozadini. Nova verzija se primenjuje pri sledećem pokretanju ili odmah, preko trake "Nova verzija je spremna" i dugmeta **"Ažuriraj sada"**. Pre ažuriranja se pravi rezervna kopija baze.

## Gde su podaci

- Baza (klijenti, usluge, računi, podešavanja): `%LOCALAPPDATA%\ProminaFakture.Data`
- PDF računi: `Dokumenti\Promina\Računi`
- Rezervne kopije: `Dokumenti\Promina\Rezervne kopije` (folder se menja u Podešavanjima; preporuka je Google Drive, OneDrive ili USB)

Rezervna kopija se pravi sama pri zatvaranju aplikacije, kad je bilo izmena. Ručno: Podešavanja > Čuvanje i kopije > **"Napravi kopiju sada"**.

## Deinstalacija

Podešavanja Windows-a > Aplikacije > **Promina Fakture** > Deinstaliraj. Uklanja se samo program; baza, PDF računi i rezervne kopije ostaju na računaru.
