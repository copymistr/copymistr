<p align="center">
  <img src="assets/logo.png" alt="CopyMistr.cz" width="280">
</p>

<h1 align="center">CopyMistr.cz</h1>

<p align="center">
  <strong>AI copywriter pro české e-shopy</strong><br>
  Produktové popisky, SEO texty, newslettery a reklamy v kvalitní češtině.
</p>

<p align="center">
  <a href="https://www.copymistr.cz">Web</a> •
  <a href="https://www.copymistr.cz/register">Vyzkoušet zdarma</a> •
  <a href="#funkce">Funkce</a> •
  <a href="#jak-to-funguje">Jak to funguje</a> •
  <a href="#cenove-tarify">Cenové tarify</a> •
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Powered%20by-Claude%20(Anthropic)-orange?style=flat-square" alt="Powered by Claude">
  <img src="https://img.shields.io/badge/Jazyk-Čeština-blue?style=flat-square" alt="Czech language">
  <img src="https://img.shields.io/badge/Export-Shoptet%20%7C%20WooCommerce-green?style=flat-square" alt="Export">
  <img src="https://img.shields.io/badge/Stav-Live-brightgreen?style=flat-square" alt="Live">
</p>

---

## Co je CopyMistr?

CopyMistr.cz je AI nástroj pro tvorbu textů pro české e-shopy. Na rozdíl od generických AI nástrojů je optimalizovaný pro český jazyk a e-commerce.

**Hlavní výhody:**

- **Kvalitní čeština** — filtry anglicismů, klišé a AI vzorců
- **Ověřování faktů z webu** — AI si před generováním najde reálné informace o produktu
- **Brand profil** — AI si pamatuje váš styl, tón a cílovou skupinu
- **SEO optimalizace** — automatické skórování 0-100 s tipy pro zlepšení
- **Hromadné zpracování** — nahrajte CSV, vygenerujte stovky popisků najednou
- **Export pro Shoptet a WooCommerce** — CSV kompatibilní s českými e-shop platformami

## Funkce

### 5 typů obsahu

| Typ | Popis |
|-----|-------|
| **Popisky produktů** | Krátký, dlouhý nebo oba typy popisu. 2-3 varianty na výběr. |
| **SEO texty** | Meta titulky, popisy, texty kategorií s automatickým SEO skóre. |
| **Newslettery** | Nový produkt, slevy, opuštěný košík. Předmět + tělo emailu. |
| **FB/Instagram reklamy** | Příspěvky, stories, carousel, reels. FOMO, emoce, konverze. |
| **Přepis textu** | Unikátní popisky z dodavatelských textů. Konec penalizací od Google. |

### AI Pipeline — 6 vrstev zpracování

```
1. Brand profil      → AI načte váš styl a tón
2. Web search        → Stáhne reálné info o produktu z webu
3. Claude (Anthropic) → Vygeneruje text
4. Filtr češtiny     → Odstraní anglicismy a klišé
5. Ověření faktů     → Křížová kontrola proti zdrojům
6. SEO analýza       → Skóre 0-100 s tipy
```

### Hromadné generování z CSV

Nahrajte CSV soubor s produkty, CopyMistr vygeneruje popisky pro všechny najednou:

- Automatická detekce sloupců (AI analyzuje strukturu)
- Paralelní zpracování (3 produkty současně)
- Export pro Shoptet, WooCommerce nebo obecný CSV
- Preview před generováním s odhadem spotřeby

## Jak to funguje

### 1. Nastavte brand profil

Vyplňte název e-shopu, tón komunikace a cílovou skupinu. Od tarifu Business může AI dohledat informace automaticky.

### 2. Zadejte produkt

Název, vlastnosti, klíčová slova. Nebo nahrajte CSV s celým katalogem.

### 3. Získejte texty

2-3 varianty s SEO skóre. Zkopírujte, exportujte, nebo stáhněte jako CSV.

## Cenové tarify

| | Zdarma | Start | Business | Premium |
|---|---|---|---|---|
| **Cena** | 0 Kč | 499 Kč/měs | 999 Kč/měs | 2 499 Kč/měs |
| **Generování** | 5 na zkoušku | 100/měsíc | 250/měsíc | 800/měsíc |
| **Brand profily** | 1 | 1 | 3 | 5 |
| SEO skóre | ✅ | ✅ + tipy | ✅ + tipy | ✅ + tipy |
| Filtry češtiny | ✅ | ✅ | ✅ | ✅ |
| AI dohledání na webu | | ✅ | ✅ | ✅ |
| Brand profil s AI | | | ✅ | ✅ |
| Hromadné generování | | | ✅ | ✅ |
| Ověření faktů | | | ✅ | ✅ |
| Prioritní podpora | | | | ✅ |

[Vyzkoušet zdarma →](https://www.copymistr.cz/register)

## Tech Stack

| Vrstva | Technologie |
|--------|-------------|
| **Frontend** | React, TypeScript, Tailwind CSS, Framer Motion |
| **Backend** | Python, FastAPI, SQLite |
| **AI** | Claude Sonnet 4.6 (Anthropic) + Haiku pro SEO tipy |
| **Platby** | Stripe (subscription + jednorázové kredity) |
| **Hosting** | Ubuntu VPS, Nginx, Let's Encrypt |
| **Monitoring** | Sentry (frontend + backend) |
| **Email** | SMTP (Wedos) |

## Bezpečnost

- HTTPS s TLS 1.2+ a HSTS
- JWT autentizace + Google OAuth
- Rate limiting na všechny endpointy
- SSRF ochrana (IPv4 + IPv6)
- CSV injection prevence
- Prompt injection sanitizace
- Fail2ban pro SSH
- Denní zálohy databáze
- GDPR compliance

## FAQ

**Jak se CopyMistr liší od ChatGPT?**

ChatGPT je univerzální chatbot. CopyMistr je specializovaný nástroj který si pamatuje váš brand, ověřuje fakta z webu, filtruje anglicismy a generuje SEO optimalizované texty. Ušetříte hodiny copy-paste práce.

**Je čeština opravdu kvalitní?**

Ano. CopyMistr používá Claude od Anthropic — model s nejlepším porozuměním češtiny. Navíc výstup prochází přes filtry anglicismů, klišé a AI vzorců.

**Podporujete Shoptet?**

Ano. Export je kompatibilní s formátem Shoptet CSV importu včetně sloupců code, pairCode, name, description, meta_title a meta_description.

**Můžu to vyzkoušet zdarma?**

Ano — 5 generování zdarma bez nutnosti zadávat platební kartu.

## Kontakt

- **Web:** [www.copymistr.cz](https://www.copymistr.cz)
- **Email:** info@copymistr.cz
- **Medium:** [CopyMistr.cz na Medium](https://medium.com/@info_32224)

---

<p align="center">
  <a href="https://www.copymistr.cz">
    <img src="https://img.shields.io/badge/Vyzkoušet%20zdarma-CopyMistr.cz-6366F1?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cGF0aCBkPSJNMTIgMkw0IDdWMTdMMTIgMjJMMjAgMTdWN0wxMiAyWiIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIyIiBmaWxsPSJub25lIi8+PC9zdmc+" alt="Vyzkoušet zdarma">
  </a>
</p>

<p align="center">
  Vytvořeno v České republice 🇨🇿
</p>
