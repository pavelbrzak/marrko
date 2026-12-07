MARRKO – webová aplikace / PWA

Obsah:
- index.html: aplikace
- manifest.webmanifest: nastavení instalace na plochu
- service-worker.js: offline cache
- icon-*.png: přesné logo dodané uživatelem

Nasazení:
Nahrajte celý obsah této složky na statický hosting s HTTPS (např. Vercel).
Po zveřejnění otevřete URL v Safari na iPhonu a použijte Sdílet → Přidat na plochu.

Poznámka k datům:
Aktuální verze ukládá data do localStorage daného prohlížeče/zařízení.
Pro synchronizaci mezi iPhonem a počítačem bude potřeba doplnit databázi a přihlášení.
Export/import JSON zůstává k dispozici pro zálohování a přenos dat.
