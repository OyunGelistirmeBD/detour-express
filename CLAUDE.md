# Detour Express — çalışma kuralları

## Yedek kuralı (zorunlu)

Sahibi ayrıca yedek almıyor. `main` dalına her güncellemeden ÖNCE, o anki sürümün yedeğini al:

1. `index.html` içindeki `<title>` satırından mevcut sürümü oku (ör. `Detour Express v3.13`).
2. Mevcut `main`'i yedek dalı olarak gönder:
   `git push origin origin/main:refs/heads/yedek/v3.13`
   (Klon sığsa `git push origin HEAD:refs/heads/yedek/<sürüm>` — değişiklikleri commit etmeden önce.)
3. Yedek dalı gönderilemezse `main`'e push ETME; durumu kullanıcıya söyle.
4. Ancak bundan sonra yeni sürümü commit edip `main`'e gönder.

Notlar:
- Etiket (tag) push'u bu ortamda bağlantı kopmasıyla reddediliyor; yedek için dal kullan.
- Yedek dallarını silme, üzerine yazma (`--force` yok). Aynı sürüm adı zaten varsa `yedek/<sürüm>-2` gibi yeni ad ver.
- Geri dönmek gerekirse: GitHub'da `yedek/<sürüm>` dalına geç → "Code → Download ZIP", ya da o dalı `main`'e geri al.

## Sürüm güncellerken

- `index.html` `<title>` içindeki sürüm numarasını artır.
- `sw.js` içindeki önbellek adını (`var C='detour-express-v…'`) değiştir ki telefonlar yeni sürümü alsın.
