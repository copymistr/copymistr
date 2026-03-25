# CSV formáty pro import a export

## Import — nahrání produktů

CopyMistr automaticky detekuje strukturu vašeho CSV. Nemusíte dodržovat přesný formát — AI analyzuje hlavičku a první řádky.

### Doporučená struktura

```csv
nazev;kategorie;vlastnosti;klicova_slova
Pleťový krém s šípkovým olejem;Kosmetika;přírodní, šípkový olej, rakytník;pleťový krém přírodní
Běžecké boty Nike Pegasus 41;Obuv;282g, React pěna, mesh svršek;běžecké boty pánské
```

### Podporované oddělovače
- Středník (`;`) — výchozí pro české CSV
- Čárka (`,`)
- Tabulátor

### Kódování
- UTF-8 (doporučeno)
- Windows-1250 (automatická detekce)

## Export — Shoptet

Formát kompatibilní s Shoptet CSV importem:

```csv
"code";"pairCode";"name";"short_description";"description";"meta_title";"meta_description"
"SKU001";"";"Pleťový krém";"Krátký popis...";"Dlouhý popis...";"Meta titulek";"Meta popis"
```

| Sloupec | Popis |
|---------|-------|
| code | Kód produktu (SKU) |
| pairCode | Kód párování variant (prázdné pro produkty bez variant) |
| name | Název produktu |
| short_description | Krátký popis |
| description | Dlouhý popis |
| meta_title | SEO titulek (max 60 znaků) |
| meta_description | SEO popis (max 160 znaků) |

## Export — WooCommerce

Formát kompatibilní s WooCommerce CSV importem:

```csv
"SKU","Name","Short description","Description","Categories","Tags"
"SKU001","Pleťový krém","Krátký popis...","Dlouhý popis...","Kosmetika","přírodní, krém"
```

## Export — obecný

Universální formát se středníkem:

```csv
"nazev";"puvodni_popisek";"novy_popisek";"meta_title";"meta_description";"seo_skore"
"Pleťový krém";"Starý popis...";"Nový popis...";"Meta titulek";"Meta popis";87
```
