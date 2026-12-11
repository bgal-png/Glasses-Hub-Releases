# GlassIS

Aplikace pro práci s importy brýlí: **Vyplnění** (Nový import, Auto-Filler,
Barcode Checker), **Obrázky** a **Validace**.

## Stažení

**[Stáhnout GlassesHub.exe](https://github.com/bgal-png/Glasses-Hub-Releases/releases/latest/download/GlassesHub.exe)**
(vždy nejnovější verze, bez přihlášení)

Nic se neinstaluje – soubor si uložte, kam chcete (třeba do Dokumentů
nebo na plochu), a spusťte ho.

## První spuštění

1. **Windows může ukázat „Systém Windows ochránil váš počítač“** (aplikace
   není podepsaná). Klikněte na *Další informace* → *Přesto spustit*.
2. **Nastavení** (ozubené kolo vpravo nahoře) → *Data katalogu*:
   - **Repo snapshotu** a **Token snapshotu** – obojí vám pošle správce
     GlassIS. Token jen čte katalog, nic s ním změnit nejde.
   - **Větev** nechte, jak je.
   - **URL databáze nechte prázdné** – to je jen pro správce.

   Kdo dřív používal Glasses Filler, má to vyplněné samo.
3. Podle toho, co budete dělat:
   - **Obrázky:** potřebují nainstalovaný Microsoft Edge (ve Windows bývá).
     Přihlášení k EssilorLuxottica zadejte v Obrázky → *Přihlašovací údaje
     EssilorLuxottica…*
   - **Nový import:** při prvním použití si vyberete svou *Složku importů*.
   - **Validace:** nepotřebuje nic.

## Aktualizace

Probíhají samy: když vyjde nová verze, aplikace ji při spuštění nabídne
(tlačítko *Aktualizace* nahoře). Stačí potvrdit, aplikace se vymění
a znovu spustí.

## Když něco nejde

- **Auto-Filler píše, že katalog není načtený nebo chybí zdroj dat:**
  zkontrolujte repo a token v Nastavení, pak *Obnovit katalog* (F5).
- **Token přestal fungovat** (vypršel): o nový si řekněte správci GlassIS.
- Ostatní problémy hlaste správci GlassIS.

---

Tohle repo obsahuje jen hotové verze aplikace a veřejná referenční data
pro Validaci (složka `data/`).
