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

Každou úlohu vypni před prvním během, který má během dovolené odpadnout.

- [ ] **Storna** – v databázovém agentovi vypnout úlohu (JOB) pro automatické zasílání storen. Spouští se **denně ve 12:00**.
- [ ] **Upomínky z Money** – u obou akcí v [[Návody/CSW automatik/CSW automatik – přehled|CSW automatiku]] posunout začátek platnosti podle pokynů JW. Upomínky se odesílají **každé pondělí**.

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
