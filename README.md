# 🛡️ RetroMuz Pack - Reklam Koruması

RetroMuz Pack kullanan otellerin ortak reklam filtresi. Oyuncuların oyunda başka otellerin adını ve adresini yazmasını engeller.

**Hiçbir şey indirmen gerekmez.** Otelin bu dosyaları saatte bir buradan kendisi çeker.

## 📁 Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `reklam-korumasi` | Yazılması yasak otellerin listesi |
| `reklam-algoritmasi.json` | Hileli yazımları yakalayan kurallar |

## ⚙️ Nasıl çalışır?

1. Liste burada güncellenir.
2. Otelin yeni listeyi en geç bir saat içinde alır.
3. Reklam içeren mesaj gönderilmez, oyuncu uyarılır ve yetkililere haber gider.

Oyuncu otomatik olarak susturulmaz ya da yasaklanmaz. Kararı otelin yetkilileri verir.

GitHub'a ulaşılamazsa koruma durmaz, otelin elindeki son listeyle devam eder.

## 🏨 İlk kurulum

1. Yönetim panelinde **Reklam koruması** sayfasını aç.
2. **Kendi otel adınızı girin** kutusuna otelinin adını yaz ve kaydet.
3. **Dene** kutusuna bir cümle yazıp sonucu gör.

Kendi otelin bu listede olsa bile adını ve adresini kendi otelinde yazabilirsin.

## 🔧 Panelden yapabileceklerin

- **Şimdi yenile:** Bir saat beklemeden son listeyi alır.
- **Yalnız bu otel için:** Sadece kendi otelinde geçerli yasaklar ekler.
- **Son yakalananlar:** Kimin, nerede, ne yazdığını gösterir.
- Korumayı tamamen kapatmak için **Eklentiler** sayfasını kullan.

## 🔒 Gizlilik

Otelin buradan yalnızca dosya indirir. Oyuncuların, mesajların ve otelinin bilgileri buraya gönderilmez.

## ➕ Otel ekletmek ya da hata bildirmek

Listede eksik bir otel varsa ya da normal bir kelime yanlışlıkla engelleniyorsa **Issues** bölümünden yaz.
