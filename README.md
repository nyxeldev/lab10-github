# lab10-github\
\
> Bu qator GitHub veb-interfeysi orqali qoshildi (pull sinovi uchun).

**Git asoslari** fanidan 10-laboratoriya ishi uchun namunaviy repozitoriya.

Bu repozitoriyada GitHub bilan autentifikatsiyaning ikkita usuli amalda sinaladi:

1. **HTTPS + Personal Access Token (classic)** - token Windows Credential Manager
   omborida saqlanadi va Git uni avtomatik ishlatadi.
2. **SSH kalit juftligi** - ochiq kalit GitHub'ga qo'shiladi, yopiq kalit
   kompyuterda qoladi; `~/.ssh/config` fayli orqali host taxallusi beriladi.

## Tarkibi

| Fayl | Vazifasi |
|------|----------|
| `app.py` | Oddiy konsol dasturi |
| `notes.md` | Push / pull / fetch amallarini sinash uchun matn fayli |

## Ishga tushirish

```bash
python app.py
```
_Oxirgi tahrir: GitHub veb-interfeysi orqali (SSH pull sinovi)._
