---
vytvořeno: 2026-12-14
tags:
  - wms
  - inventura
---
# Konec roku: zastavení objednávek do WMS a inventura

Na konci roku zastavujeme posílání objednávek do WMS (skladový systém NETTO) a připravujeme systém na inventuru skladu. Obojí řídí procedura `Nobilis_Flow_Objednavek` v databázi Money S4 pomocí dvou parametrů. Termíny posílá Jana Wittgruberová, inventuru vede Veronika, skladový manažer.

## Přehled

| Kdy | Krok | Provádí | Pokyn dává |
|---|---|---|---|
| S předstihem, hned po obdržení termínů | Nastavit v proceduře datum, do kterého jdou objednávky do WMS | IT | Jana Wittgruberová |
| V den inventury | Zkontrolovat Money, zapnout režim inventury | IT | Veronika |
| V den inventury | Provést dealokace v NETTO | vedoucí expedice | Veronika |
| V den inventury | Vypnout přenosy na VM26, nastavit číslo inventury, vypnout zálohovací job, zálohovat | IT | Veronika |
| Po potvrzení dokončené inventury | Vrátit proceduru do běžného provozu, zapnout přenosy, smazat zálohy, zapnout zálohovací job | IT | Veronika |

## Parametry procedury Nobilis_Flow_Objednavek

| Parametr | Běžný provoz | Konec roku | Účinek |
|---|---|---|---|
| `@FiltrDatumVystaveniDo` | `'20301220'` | datum od Jany ve tvaru `'RRRRMMDD'` | Do WMS odejdou jen objednávky s datem vystavení do tohoto dne včetně (`<=`). Pozdější objednávky procedura sama zadrží, dokud datum nevrátíme. Čas z termínu neřešíme, rozhoduje jen datum. |
| `@RezimInventury bit` | `0` | `1` | Vypne přenos všech stavů, které ovlivňují sklady, do WMS. |

Průběh inventury ukazuje pohled `Nobilis_Inventura_WMS_Money`. Hodnota `ID_CYCLECOUNTH` v něm je číslo inventury ve WMS (loni `9`). Před každou inventurou ji přepíšeme na číslo aktuální inventury, které nahlásí Veronika.

## Úprava procedury

Oba parametry měníme stejně:

1. V SQL Server Management Studiu se připojíme k serveru s databází Money S4.
2. V databázi otevřeme **Programmability → Stored Procedures → Nobilis_Flow_Objednavek → Modify**.
3. Přepíšeme hodnotu parametru.
4. Stiskneme **Execute** (F5). Tím se procedura uloží.
5. Proceduru otevřeme znovu přes **Modify** a zkontrolujeme, že v ní je nová hodnota.

Pohled `Nobilis_Inventura_WMS_Money` upravíme stejně, jen ve složce **Views**.

## Postup 1: Nastavení data (s předstihem)

1. Jana Wittgruberová pošle termín, do kdy se mají objednávky pouštět do WMS.
2. V proceduře `Nobilis_Flow_Objednavek` nastavíme datum:
   ```sql
   SET @FiltrDatumVystaveniDo = 'RRRRMMDD'; /*Zde nastavíme datum VČETNĚ <=, do kterého chceme objednávky poslat ještě ke zpracování do WMS*/
   ```
3. Proceduru uložíme.

Datum se nastavuje předem. Objednávky vystavené po tomto dni systém do WMS sám nepustí, zůstanou v Money a odejdou až po návratu data.

## Postup 2: Den inventury

### Kontrola v Money

1. Otevřeme **Frontu importu z XML** a pokročilým filtrem vyfiltrujeme záznamy ve stavu „Nezpracováno“ a „Zpracováno s chybou“. Seznam musí být prázdný.
   - Záznam ve stavu „Nezpracováno“ zatím nezpracoval automat na VM21. Počkáme, až ho zpracuje.
   - Záznam ve stavu „Zpracováno s chybou“ otevřeme, vyřešíme příčinu, nastavíme stav „Nezpracováno“ a uložíme. Automat ho zpracuje znovu. Příklady řešení jsou v poznámkách [[Návody/Praxe/Stav Připraveno ke kontrole u expedované zásilky|Stav Připraveno ke kontrole u expedované zásilky]] a [[Návody/Praxe/Chybějící objednávka v Money|Chybějící objednávka v Money]].
2. V **Objednávkách přijatých** zkontrolujeme, že žádná objednávka nevisí v nedokončeném stavu. Nedokončené jsou všechny stavy mezi „přijato“ a „expedováno“: k alokaci, k expedici, probíhá vychystání a připraveno ke kontrole.

### Režim inventury

3. V proceduře `Nobilis_Flow_Objednavek` nastavíme `@RezimInventury bit = 1` a proceduru uložíme.

### Dealokace

4. Vedoucí expedice provede v NETTO dealokace. Na další krok počkáme, až dealokace potvrdí.

### Vypnutí přenosů

5. Připojíme se na server [[Návody/Vzdálené servery a co na nich je/WMS|VM26]] a v aplikaci NETTOInterface (sleduje upload a download mezi NETTO a Money) vypneme všechny přenosy.

   ⚠️ Ze serveru VM26 odcházíme jen zavřením okna vzdálené plochy, nikdy se neodhlašujeme. Po odhlášení by se NETTOInterface musel znovu spustit z plochy.

### Číslo inventury

6. V pohledu `Nobilis_Inventura_WMS_Money` přepíšeme `ID_CYCLECOUNTH` na číslo aktuální inventury od Veroniky a pohled uložíme.

### Vypnutí zálohovacího jobu

7. Na serveru VM26, kde běží databáze `NETTOControl`, se v SQL Server Management Studiu připojíme k SQL Serveru. Otevřeme **SQL Server Agent → Jobs**, klikneme pravým tlačítkem na job **BackupNetto** a zvolíme **Disable**.
8. Kontrola: v **SQL Server Agent → Job Activity Monitor** má job BackupNetto ve sloupci **Enabled** hodnotu **No**.

### Zálohy databáze NETTOControl

Databáze `NETTOControl` běží na serveru VM26. Podle pokynů Veroniky ji zálohujeme dvakrát a zálohy zkopírujeme na plochu serveru VM26:

| Kdy | Soubor |
|---|---|
| Po navedení inventury | `NETTO_inventura_RRRRMMDD_1_po_navedeni.bak` |
| Po spočítání stavů | `NETTO_inventura_RRRRMMDD_2_po_spocitani.bak` |

Ze záloh se vrátíme, když inventura selže.

#### Kam SQL Server zálohy ukládá

SQL Server zapisuje zálohu pod svým služebním účtem. Ten obvykle nemá přístup na plochu přihlášeného uživatele, takže zálohu nejde uložit rovnou na plochu. Uložíme ji proto do výchozí složky záloh a odtud ji zkopírujeme.

Výchozí složku zjistíme jedním z těchto způsobů:

- V SSMS klikneme pravým tlačítkem na server a otevřeme **Properties → Database Settings**. Složka je v oddílu **Database default locations**, v řádku **Backup**.
- Dotazem (funguje od SQL Serveru 2019):
  ```sql
  SELECT SERVERPROPERTY('InstanceDefaultBackupPath') AS VychoziSlozkaZaloh;
  ```
- Dotazem na posledních pět záloh databáze. Sloupec `physical_device_name` ukazuje celou cestu k souboru:
  ```sql
  SELECT TOP 5 bs.database_name, bs.backup_finish_date, bmf.physical_device_name
  FROM msdb.dbo.backupset bs
  JOIN msdb.dbo.backupmediafamily bmf ON bs.media_set_id = bmf.media_set_id
  WHERE bs.database_name = N'NETTOControl'
  ORDER BY bs.backup_finish_date DESC;
  ```

#### Záloha v SSMS

1. V **Object Exploreru** rozbalíme **Databases**, klikneme pravým tlačítkem na databázi `NETTOControl` a zvolíme **Tasks → Back Up…**
2. Na stránce **General** nastavíme:
   - **Backup type**: Full,
   - zaškrtneme **Copy-only backup**, aby mimořádná záloha nenarušila řetězec běžných záloh,
   - **Back up to**: Disk.
3. V seznamu **Destination** označíme každý předvyplněný soubor a dáme **Remove**. Jinak by se nová záloha připsala do existujícího souboru.
4. Klikneme na **Add…**. V okně je předvyplněná výchozí složka záloh. Na konec cesty doplníme název souboru, například `NETTO_inventura_RRRRMMDD_1_po_navedeni.bak`, a potvrdíme **OK**.
5. Na stránce **Media Options** zaškrtneme **Verify backup when finished**.
6. Potvrdíme **OK**. Záloha je hotová, když SSMS ohlásí „The backup of database 'NETTOControl' completed successfully“.

Stejnou zálohu jde udělat i dotazem:

```sql
BACKUP DATABASE [NETTOControl]
TO DISK = N'<výchozí složka záloh>\NETTO_inventura_RRRRMMDD_1_po_navedeni.bak'
WITH COPY_ONLY, INIT, CHECKSUM, STATS = 10;

RESTORE VERIFYONLY
FROM DISK = N'<výchozí složka záloh>\NETTO_inventura_RRRRMMDD_1_po_navedeni.bak'
WITH CHECKSUM;
```

#### Zkopírování zálohy na plochu VM26

1. Na serveru VM26 otevřeme v Průzkumníku výchozí složku záloh.
2. Soubor `.bak` zkopírujeme na plochu téhož serveru.
3. Ověříme, že kopie má stejnou velikost jako originál.

## Postup 3: Po inventuře

Až Veronika potvrdí, že je inventura dokončená:

1. V proceduře vrátíme `@RezimInventury bit = 0`.
2. Nastavíme `@FiltrDatumVystaveniDo = '20301220'`, aby se objednávky zase uvolnily do WMS.
3. Proceduru uložíme.
4. Teprve potom na serveru VM26 znovu zapneme v aplikaci NETTOInterface přenosy mezi NETTO a Money.
5. Ověříme, že objednávky znovu padají do terminálů. Když nepadají, postupujeme podle poznámky [[Návody/Praxe/Objednávky nepadají do NETTO|Objednávky nepadají do NETTO]].
6. Až Veronika potvrdí, že po inventuře vše běží, smažeme obě zálohy z plochy VM26 i z výchozí složky záloh. Mažeme klávesou **Delete**, ne Shift+Delete, aby soubory pro jistotu zůstaly v koši.
7. V **SQL Server Agent → Jobs** klikneme pravým tlačítkem na job **BackupNetto** a zvolíme **Enable**.
8. Kontrola: v **Job Activity Monitor** má job BackupNetto ve sloupci **Enabled** hodnotu **Yes**. Druhý den přes **View History** ověříme, že další plánovaný běh proběhl bez chyby.

## Kontrolní seznam

S předstihem:
- [ ] Datum od Jany nastavené v `@FiltrDatumVystaveniDo` a procedura uložená

V den inventury:
- [ ] Fronta importu z XML bez záznamů „Nezpracováno“ a „Zpracováno s chybou“
- [ ] Žádná objednávka ve stavu k alokaci, k expedici, probíhá vychystání nebo připraveno ke kontrole
- [ ] `@RezimInventury bit = 1` a procedura uložená
- [ ] Vedoucí expedice potvrdil dealokace v NETTO
- [ ] Přenosy v NETTOInterface na VM26 vypnuté
- [ ] `ID_CYCLECOUNTH` v pohledu `Nobilis_Inventura_WMS_Money` nastavené na číslo od Veroniky
- [ ] Job BackupNetto vypnutý (Enabled = No)
- [ ] Záloha NETTOControl po navedení inventury zkopírovaná na plochu VM26
- [ ] Záloha NETTOControl po spočítání stavů zkopírovaná na plochu VM26

Po potvrzení od Veroniky:
- [ ] `@RezimInventury bit = 0`
- [ ] `@FiltrDatumVystaveniDo = '20301220'` a procedura uložená
- [ ] Přenosy v NETTOInterface zapnuté
- [ ] Objednávky padají do terminálů
- [ ] Zálohy smazané z plochy VM26 i z výchozí složky záloh (zůstávají v koši)
- [ ] Job BackupNetto zapnutý (Enabled = Yes)
- [ ] Další běh jobu BackupNetto proběhl bez chyby

## Související poznámky

- [[Návody/Vzdálené servery a co na nich je/WMS|VM26]]
- [[Návody/WMS/Prostředí WMS - Netto kontrol + expedice|Prostředí WMS – NETTO kontrol a expedice]]
- [[Návody/Praxe/Objednávky nepadají do NETTO|Objednávky nepadají do NETTO]]
