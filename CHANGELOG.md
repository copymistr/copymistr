# Changelog

Všechny důležité změny v CopyMistr.cz.

## [1.0.0] - 2026-03-25

### Přidáno
- 5 typů generátorů: popisky produktů, SEO texty, newslettery, FB/Instagram reklamy, přepis textu
- Brand profil s AI dohledáním (web search + AI analýza)
- Multi-brand podpora (až 5 profilů podle tarifu)
- Hromadné generování z CSV s automatickou detekcí sloupců
- Export pro Shoptet a WooCommerce
- SEO skóre 0-100 s AI tipy (Claude Haiku)
- Ověření faktů (křížová kontrola proti webovým zdrojům)
- Nastavitelné filtry: anglicismy, klišé, činný rod
- Web search enrichment — AI ověřuje fakta před generováním
- Stripe platební brána (subscription + jednorázové kredity)
- Google OAuth přihlášení
- Email notifikace (uvítací email, limit upozornění, reset hesla)
- Admin panel se správou uživatelů a systémovými metrikami
- Responzivní design (mobile-first)
- GDPR compliance (obchodní podmínky, ochrana osobních údajů)
- Sentry monitoring (frontend + backend)
- Cookie consent banner
- Google Analytics
- Denní zálohy databáze

### Bezpečnost
- HTTPS s HSTS a security headers
- JWT autentizace s hashovanými tokeny
- Rate limiting na všechny endpointy
- SSRF ochrana (IPv4 + IPv6)
- CSV injection prevence
- Prompt injection sanitizace
- Fail2ban pro SSH
- Email verifikace + blacklist jednorázových domén
- Normalizace emailů (anti-abuse)
- Minimální komplexita hesel (8 znaků, velké+malé+číslice)
