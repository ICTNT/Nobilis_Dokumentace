---
vytvořeno: 2023-03-31
upraveno: 2026-12-16
tags:
  - edi
---
# EDI

EDI je automatická výměna dokladů (objednávka, dodací list, faktura) mezi naším Money S4 a systémem odběratele. Používají ho velcí odběratelé, například lékárny (Pilulka), Rohlik.cz, Alza nebo dm. Naším EDI komunikátorem je ORION od firmy Grit.

## Jak to funguje

1. Odběratel pošle objednávku přes svého EDI providera. ORION ji přijme, ověří, že je platná, a předá nám ji jako XML.
2. Komunikátor na serveru VM31 XML přeloží (transformační šablona) a uloží do složky `in`. Doklady pro odběratele jdou přes složku `out`.
3. Money objednávku naimportuje (Money → EDI komunikace → Import z XML, import objednávek přijatých). Úspěšně zpracovaný soubor jde do archivu, neúspěšný do složky error.
4. Objednávka z EDI má v popisu `ORION` a nejvyšší prioritu odbavení (1). Naimportuje se bez stavu: zákaznické oddělení ji zkontroluje, doplní smluvní ceny (viz níže), případně upraví a požádá o alokaci.
5. Expedice zboží zabalí.
6. Z Money odejde do EDI dodací list (DESADV) a faktura (INVOIC), k faktuře se posílá e-mail s PDF (Money → EDI komunikace). Když odběratel chce SSCC na kartonech, dodací list se v ORIONu zastaví na stopce a odejde, až expedice zadá kartony (viz Expedice).

Odběratel, dodavatel, místo dodání i položky mají čárové kódy:

- **GLN** označuje firmu nebo konkrétní místo: odběratele, fakturační místo a místo dodání (sklad). Odběratel a místo dodání můžou mít stejný GLN.
- **GTIN (EAN)** označuje položku. Podle něj Money hledá položku v katalogu.

> [!warning] Ceny z EDI se nepřebírají
> Money ceny z XML objednávky nepřebírá a přepíše je na aktuální ceny z ceníku. Smluvní ceny se tak u EDI objednávek samy neuplatní. Zákaznické oddělení je musí do objednávky zadat ručně.

## Kde co najdeš

| Co | Kde |
|---|---|
| ORION (webové rozhraní) | https://orion.grit.eu/orionsso/login, přijaté objednávky v Prodej → Přijaté objednávky |
| Podpora ORIONu | `podpora.orion@grit.cz`, pracovní dny 8–16 |
| Komunikátor a složky `in` a `out` | server VM31 |
| Import objednávek a export dodacích listů a faktur | Money → EDI komunikace |
| Náš EDI identifikátor (GLN Nobilis Tilia) | 8595100200006 |

## Kam patří GLN v Money

Ukázka na objednávce od Pilulky: vlevo detail objednávky v ORIONu, vpravo karta firmy v Money (Adresář → Firmy → karta firmy).

![[EDI - GLN v Money - Uživatelské proměnné.jpg]]

Na kartě firmy, záložka **Uživatelské proměnné**, dole:

| Pole v Money | Co do něj patří | Odkud v objednávce ORION |
|---|---|---|
| `EAN_Odb…` | GLN místa dodání | Místo dodání |
| `EAN_Fakt` | GLN fakturačního místa | Fakturační místo |
| `EAN_Prov` | GLN odběratele | Odběratel |
| Rozesílka název, ulice, město, PSČ, stát | adresa místa dodání | adresa u Místa dodání |

*Popisky polí jsou na snímku částečně zakryté šipkami, přesný název ověř v Money.*

![[EDI - GLN v Money - Obchod.jpg]]

Na kartě firmy, záložka **Obchod**:

- pole **GLN**: v ukázce je v něm GLN místa dodání,
- **Ceníky přiřazené k této firmě** a **Cenové hladiny přiřazené k této firmě**: cenové podmínky odběratele.

## Zavedení nového zákazníka

### Kdo co dělá

| Role | Úkol |
|---|---|
| Obchodník (key account manager) | smlouva, kontakt na zákazníka, domluva testu a prvního závozu |
| Obchod (Jakub Rattay, Petra Fialová) | karta zákazníka v Money včetně GLN, dodacích míst a cenových podmínek |
| Správce ERP | podklady od zákazníka, požadavek na podporu ORIONu, kontrola importu a exportu |
| Zákaznické oddělení | ví o testovací objednávce, EDI objednávky kontroluje, ručně zadává smluvní ceny a posílá k alokaci |
| Expedice | rozdělení zboží do kartonů, SSCC a tisk etiket v ORIONu |
| Účtárna | faktury k EDI objednávkám |

### Postup

1. **Podklady od zákazníka.** Po podpisu smlouvy si vyžádej:
   - jeho EDI providera, se kterým se ORION propojí,
   - implementační příručky zpráv, které si budeme posílat: objednávka (ORDERS), odpověď na objednávku (ORDRSP), dodací list (DESADV), faktura (INVOIC), a jejich standard (například EANCOM),
   - logistický manuál: značení kartonů a palet, etikety, avizace nebo rezervace závozu,
   - GLN odběratele, fakturačního místa a všech dodacích míst.

   Zákazníkovi předej náš GLN 8595100200006.
2. **Propojení v ORIONu.** Napiš na podporu ORIONu. Předmět ve tvaru „Nobilis Tilia – předmět požadavku“, na navazující zprávy použij evidenční číslo z automatické odpovědi. Uveď zákazníka, jeho EDI providera, zprávy, které si budeme posílat, a dotazy ke zvláštním požadavkům z jeho manuálu. Propojení s providerem zákazníka nastaví Grit, na naší straně v ORIONu nic nezakládáme. Když zákazník chce v dodacích listech SSCC, požádej Grit, ať u něj nastaví **stopku**: dodací list z Money pak v ORIONu počká, než expedice zadá kartony a SSCC (viz Expedice).
3. **Zákazník v Money.** Obchod založí kartu firmy. GLN se vyplní podle oddílu Kam patří GLN v Money, k firmě se přiřadí ceník a cenové hladiny. Všechny položky, které bude zákazník objednávat, musí mít v katalogu EAN.
4. **Slovenský zákazník** se navíc musí zavést do transformační šablony (viz Slovenský zákazník).
5. **Test.** Běží v ostrém prostředí ORIONu, zvláštní testovací prostředí není. Se zákazníkem se domluví, které doklady jsou testovací. Zákazník pošle testovací objednávku, obvykle bez fyzického dodání. Zákaznické oddělení musí vědět, že se nemá expedovat. Ověř, že:
   - objednávka se naimportovala do Money,
   - odešel dodací list a faktura,
   - zákazník doklady přijal a obsah mu vyhovuje (SSCC, typ balení, etiketa).
6. **Ostrý provoz.** Expedice ví, jak u zákazníka značit kartony. Když zákazník vyžaduje avizaci nebo rezervaci závozu, je domluvené, kdo ji dělá.

### Kontrolní seznam

- Podklady od zákazníka: provider, implementační příručky, logistický manuál, GLN
- Požadavek na podporu ORIONu odeslaný, propojení potvrzené
- Zákazník chce SSCC: Grit nastavil stopku dodacích listů
- Karta zákazníka v Money: GLN, dodací místa, ceník a cenové hladiny
- EAN u objednávaných položek
- Slovenský zákazník: transformační šablona
- Zákaznické oddělení ví, že smluvní ceny musí do EDI objednávek zadávat ručně
- Testovací objednávka prošla do Money, dodací list a faktura odešly, zákazník je potvrdil
- Expedice ví, jak značit kartony
- Domluveno, kdo dělá avizaci závozu (pokud ji zákazník chce)

## Expedice: SSCC na kartonech v ORIONu

Když odběratel chce kód SSCC na každém kartonu, má u něj Grit nastavenou stopku: dodací list z Money zůstane v ORIONu stát a čeká, až expedice zadá kartony. Dodací list se SSCC se pak vytvoří přes službu Tvorba paletového dodacího listu. ORION všem jednotkám říká **paleta**, i když jde o karton: každá „paleta“ dostane vlastní SSCC. Počet kartonů zná až expedice při balení, z Money se předat nedá.

![[EDI - ORION - paletový dodací list.jpg]]

1. **Import z objednávky** načte položky objednávky do dodacího listu.
2. Řádek palety nahoře ukazuje Company prefix (náš 859510020), číslo palety, kontrolní číslo a z nich složený **SSCC**. Další palety jde přidat polem **Přidat počet palet**.
3. U každé položky jsou údaje GTIN, dodané množství, jednotková cena, typ balení (PCE = kus), datum trvanlivosti, číslo šarže a číslo objednávky.
4. Ve sloupci **Akce** klikni u položky na oranžovou ikonu **Rozdělit zboží na palety**.

![[EDI - ORION - rozdělení zboží na palety.jpg]]

5. V okně Rozdělení zboží na palety je předvyplněné množství k dodání a množství k rozdělení. Do pole **Počet jednotek na paletě** napiš, kolik kusů je v jednom kartonu.
6. Výsledek rozdělení ukáže počet nově vzniklých palet (kartonů) a počet zbývajících kusů.
7. Když zákazník chce datum trvanlivosti nebo číslo šarže i na nových kartonech, zaškrtni je v části Co přenést na nové palety.
8. Klikni na **Rozdělit**. Každý karton dostane vlastní SSCC.
9. Etikety SSCC vytiskni v ORIONu (Tisk SSCC etiket). Podoba etikety je pevná a upravit ji nejde.

Přepravní jednotka odchází z ORIONu vždy jako paleta. Ovlivnit jde jen měrná jednotka položky (kus, karton).

## Chyby importu a oprava XML

Typické chyby:

- **Money nenajde zákazníka.** GLN zákazníka je v Money chybně, nebo chybí úplně, protože karta firmy ještě není založená.
- **Money nenajde položku.** Zákazník má u produktu chybný EAN, například ve své kmenové (master) kartě produktu, nebo EAN chybí v našem katalogu.

Postup:

- O chybě přijde hlášení e-mailem a soubor skončí ve složce error.
- Oprav chybu v Money nebo v XML a opravené XML vrať do složky `in`. Komunikátor si ho převezme znovu.

## Slovenský zákazník: transformační šablona

Nového slovenského zákazníka je potřeba zavést do transformační šablony. Šablona mu podle GLN nastaví ceny položek funkcí `PriceSK`. Do šablony se přidá blok s jeho GLN (v ukázce `8589000069849`):

```xml
<xsl:if test="../../doc_header/party/party_ean = '8589000069849'">
    <xsl:variable name="GLN" select="doc_header/party/party_ean" />
    <xsl:element name="JednCena">
        <xsl:value-of select="utility:PriceSK(GLN, article_gtin, 1,2,3,4 )" />
    </xsl:element>
    <xsl:element name="JednCenaCM">
        <xsl:value-of select="utility:PriceSK(GLN, article_gtin, 1,2,3,4 )" />
    </xsl:element>
    <xsl:element name="JednotkovaPorizovaciCena">
        <xsl:value-of select="utility:PriceSK(GLN, article_gtin, 1,2,3,4 )" />
    </xsl:element>
</xsl:if>
```

## Na co si dát pozor

- U EDI jsou přísné podmínky dodání. Co potvrdíme, musíme dodat, jinak hrozí velké pokuty.
- Ceny z EDI objednávky se nepřebírají, Money je přepíše na ceny z ceníku. Smluvní ceny musí zákaznické oddělení zadat do objednávky ručně.
- Faktury k EDI objednávkám se nevystavují automaticky, protože EDI potřebuje dodací listy. Účtárna je vystavuje ručně.
- Zákazník může mít vlastní číselník typů balení (karton, paleta). ORION posílá vždy paletu, takže si v testu nech potvrdit, že mu to nevadí.
