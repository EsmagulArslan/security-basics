# security-basics — Kod Yazım Planı

**Derinlik · 03 · ~2 hafta (dağıtık)**

Minimum güvenlik refleksi. Capstone'un auth katmanını burada prototiple, sonra oraya taşı.

## Kurulum
```bash
cd auth && python -m venv .venv
pip install fastapi "passlib[bcrypt]" python-jose
```

## Hafta 1 — Güvenli kimlik doğrulama
1. `auth/hashing.py` — `passlib` bcrypt: `hash_password`/`verify`. Neden salt + yavaş hash?
2. `auth/jwt_demo.py` — JWT üret/doğrula, `exp` claim, imza kontrolü.
3. Rate limiting + brute-force koruması (deneme sayacı).
4. Güvenli oturum: httpOnly cookie vs bearer token tartış.

## Hafta 2 — Açıklar & pratik
1. `owasp-audit/README.md` — OWASP Top 10'ı capstone'a uygula: her madde için risk + azaltma.
2. SQL injection (ORM parametreleştirme), XSS (çıktı encode), CSRF (token), secrets (env; repoya koyma).
3. Girdi doğrulama (Pydantic) + çıkış sanitizasyonu.
4. `ctf-writeups/` — 2+ TryHackMe/picoCTF çöz, writeup yaz.

## Anahtar kavramlar
hashing vs encryption · JWT yapısı · OWASP Top 10 · least privilege · defense in depth

## Bitiş kontrolü
- [ ] auth katmanı güvenli
- [ ] OWASP denetim notları hazır
- [ ] 2+ CTF writeup

## Kaynaklar
**OWASP Top 10** (owasp.org) · **PortSwigger Web Security Academy** (ücretsiz) · **TryHackMe**
