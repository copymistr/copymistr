# Bezpečnost

## Přehled

CopyMistr.cz bere bezpečnost vážně. Tady je přehled implementovaných opatření.

## Komunikace

- HTTPS s TLS 1.2+ (Let's Encrypt)
- HSTS hlavičky (max-age=31536000)
- Security headers: X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- HTTP → HTTPS redirect

## Autentizace

- JWT tokeny s expirací
- Google OAuth 2.0
- Hashovaná hesla (bcrypt)
- Hashované reset tokeny
- Email verifikace pro nové účty
- Minimální komplexita hesel (8 znaků, velké+malé+číslice)

## Ochrana proti zneužití

- Rate limiting na všechny endpointy (per-user, per-IP)
- Rate limiting na registraci (max 3 registrace/IP/24h)
- Rate limiting na password reset (max 3/email/hodinu)
- Blacklist jednorázových email domén (3000+ domén)
- Normalizace Gmail adres (prevence multi-account abuse)
- Fail2ban pro SSH (ban po 3 pokusech)

## Ochrana dat

- SSRF ochrana (IPv4 + IPv6, blokování privátních rozsahů)
- CSV injection prevence (escape formula characters)
- Prompt injection sanitizace
- SQL injection prevence (SQLAlchemy ORM)
- PII maskování v logách
- Sentry bez PII (send_default_pii=False)
- GDPR compliance

## Stripe platby

- Webhook signature verification
- Idempotent webhook processing (DB-backed)
- Žádné ukládání platebních údajů (Stripe hosted checkout)
- 3D Secure podpora

## Nahlášení bezpečnostního problému

Pokud jste našli bezpečnostní zranitelnost, kontaktujte nás na:

**info@copymistr.cz**

Prosím nehlaste bezpečnostní problémy přes veřejné GitHub issues.
