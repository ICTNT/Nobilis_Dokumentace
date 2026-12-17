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
- [ ] **Upomínky z Money** – v [[Návody/CSW automatik/CSW automatik – přehled|CSW automatiku]] vypnout automatické zasílání upomínek. Odesílají se **každé pondělí**.

## 3. Pracovní dny expedice

- [ ] **MŠ** nastaví v databázové tabulce `DimDate` pracovní dny expedice podle pokynů **JW**.
- [ ] Zkontrolovat, že nastavené dny odpovídají harmonogramu expedice od JW.

## Související postup

[[Návody/WMS/Konec roku – zastavení objednávek do WMS a inventura|Zastavení objednávek do WMS a inventura]]
