---
vytvořeno: 2026-12-17
tags:
  - konec-roku
  - expedice
  - money
---
# Ukončení roku

## 1. Celozávodní dovolená

- [ ] Ověřit termín u JW. Datum **17. 12.** je pouze příklad.
- [ ] Nastavit celozávodní dovolenou podle termínu od JW.

> [!todo] Podklady k nastavení dovolené
> - Databázové pohledy – doplnit názvy a potřebné úpravy.
> - Skript – vložit po dodání.

## 2. Vypnutí automatického zasílání

U obou úloh posuň začátek platnosti před prvním spuštěním, které má během dovolené odpadnout.

- [ ] **Storna** – v SQL Server Agentu nastavit datum obnovení automatického zasílání storen podle pokynů JW.
- [ ] **Upomínky z Money** – u obou akcí v [[Návody/CSW automatik/CSW automatik – přehled|CSW automatiku]] posunout začátek platnosti podle pokynů JW. Upomínky se odesílají **každé pondělí**.

### Pozastavení automatického zasílání storen

1. V **SQL Server Management Studiu (SSMS)** se připoj k instanci `mssql.nobilis.local\MoneyS4`.
2. V **Object Exploreru** rozbal **SQL Server Agent → Jobs**. Klikni pravým tlačítkem na úlohu **Stornování objednávek a ZF** a vyber **Properties**.

   ![[Návody/Money S4/_přílohy/Storna-01-SQL-Agent.webp]]

3. V okně **Job Properties** vyber vlevo **Schedules**. V seznamu **Schedule list** dvakrát klikni na zobrazený řádek. Otevře se okno **Job Schedule Properties**.
4. Dole v části **Duration** nastav **Start date** na datum obnovení storen podle pokynů JW. Datum **11. 1. 2027** je pouze příklad.

   ![[Návody/Money S4/_přílohy/Storna-02-Start-date.webp]]

5. Zkontroluj zadané datum. Ostatní nastavení ponech beze změny.
6. Potvrď **OK** v okně **Job Schedule Properties** a poté znovu **OK** v okně **Job Properties**.

### Pozastavení upomínek z Money pro ČR a SR

1. Připoj se na server **VM31**. Klikni pravým tlačítkem na **Money ERP Launcher** a vyber **Spustit jako správce**.
2. Zvol **Vybrat jiný server**. U položky **MoneyS4** (`https://vm31`) klikni na **tři tečky (⋮)** a vyber **Spustit Monitor služby automatik**.

   ![[Návody/CSW automatik/_přílohy/Upominky-VM31-01-server.webp]]

3. Vpravo dole na hlavním panelu Windows klikni pravým tlačítkem na ikonu automatik a vyber **Konfigurace**.

   ![[Návody/CSW automatik/_přílohy/Upominky-VM31-02-konfigurace.webp]]

4. V průvodci pokračuj tlačítkem **Další** až k seznamu automatických akcí. Vyhledej položky `UpominkaCR` a `UpominkaSR`.

   ![[Návody/CSW automatik/_přílohy/Upominky-VM31-03-akce.png]]

5. Otevři `UpominkaCR`. V části **Platnost** nastav pole **Od** na datum, od kterého se podle JW mají upomínky znovu odesílat. Ponech **Týdně** a **Pondělí**. Ulož tlačítkem **OK**.

   ![[Návody/CSW automatik/_přílohy/Upominky-VM31-04-platnost.webp]]

6. Stejným způsobem nastav a ulož `UpominkaSR`.
7. Zkontroluj datum **Od** u obou akcí. Poté pokračuj přes **Další** až na konec průvodce a klikni na **Dokončit**.

> [!note] Datum **11. 1. 2027** na výstřižku je příklad. Pro aktuální rok použij termín od JW.

## 3. Pracovní dny expedice

- [ ] **MŠ** nastaví v databázové tabulce `DimDate` pracovní dny expedice podle pokynů **JW**.
- [ ] Zkontrolovat, že nastavené dny odpovídají harmonogramu expedice od JW.

## Související postup

[[Návody/WMS/Konec roku – zastavení objednávek do WMS a inventura|Zastavení objednávek do WMS a inventura]]
