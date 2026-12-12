---
name: aiinfo
description: Proje kökünde AIINFO.md adlı bir bağlam dosyası tutar; yapay zeka projeyi her oturumda baştan keşfetmek yerine bu dosyayı okuyarak işe başlar. Bir projede çalışmaya başlarken, kod, yapılandırma veya veritabanı değiştiren her işin sonunda ve kullanıcı AIINFO.md, proje hafızası ya da bağlam dosyasından söz ettiğinde kullan. Dosyayı oluşturur, tarih ve saat damgasıyla günceller ve projenin kural dosyalarına "önce AIINFO.md dosyasını oku" kuralını ekler.
---

# AIINFO — Proje bağlam dosyası

`AIINFO.md`, projenin oturumlar ve farklı yapay zekalar arasındaki hafızasıdır. Okuyucusu, projeyi hiç görmemiş ve önceki konuşmaların hiçbirini bilmeyen bir yapay zekadır. Dosyaya yazdığın her şeyi bu okuyucu için yaz: dosyayı okuyan, projeyi tanıyarak ve tahmin yürütmeden işe başlayabilmeli.

## 1. İşe başlarken

1. Proje kökünde dosyayı büyük/küçük harf ayırmadan ara (`AIINFO.md`, `aiinfo.md`). Varsa mevcut adı kullan; ikinci bir dosya açma.
2. Dosya varsa ve bu oturumda henüz okumadıysan, başka bir şey yapmadan önce tamamını oku.
3. Dosyadaki bilgi kodla çelişirse kod doğrudur. Çelişkiyi not et ve işin sonunda dosyada düzelt.
4. Dosya yoksa 4. bölüme göre oluştur.
5. Kural dosyalarını 2. bölüme göre kontrol et.

## 2. Kural dosyasına okuma kuralını ekle

Bu skill yalnızca kurulu olduğu araçta çalışır. Projeyi başka bir yapay zeka açtığında da dosyanın okunması için kuralı projenin kendi kural dosyalarına yaz.

1. Şu dosyalardan hangileri var, bak: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.cursor/rules/`, `.windsurfrules`, `.github/copilot-instructions.md`.
2. Var olan her dosyada `AIINFO:START` işaretini ara. Yoksa aşağıdaki bloğu dosyanın sonuna ekle. Varsa ve metni aşağıdakinden farklıysa yalnızca iki işaret arasını güncelle.
3. `.cursor/rules/` klasörü varsa bloğu `aiinfo.mdc` adlı ayrı bir dosyaya, `alwaysApply: true` ön bilgisiyle yaz.
4. Hiçbiri yoksa kökte `AGENTS.md` oluştur ve bloğu oraya yaz. Kendi aracın başka bir dosya okuyorsa (örneğin Claude Code için `CLAUDE.md`) onu da oluştur.
5. Kural dosyalarındaki diğer içeriğe dokunma.

Blokta dosyanın projedeki gerçek adını kullan:

```markdown
<!-- AIINFO:START -->
## Proje bağlamı: AIINFO.md

- Bu oturumda `AIINFO.md` dosyasını henüz okumadıysan, başka hiçbir şey yapmadan önce tamamını oku. Projeyi bu dosyadan öğren; orada yazan bir şeyi yeniden keşfetmeye veya varsaymaya çalışma.
- Dosyadaki bilgi kodla çelişiyorsa kod doğrudur; çelişkiyi dosyada düzelt.
- Kod, yapılandırma, veritabanı veya altyapıyı değiştiren her işin sonunda `AIINFO.md` dosyasını güncelle: ilgili bölümü yerinde düzelt, değişiklik günlüğüne tarih ve saatle bir satır ekle, en üstteki "Son güncelleme" satırını yenile.
- Dosyaya parola, API anahtarı, token, PIN gibi gizli değerler yazma; yalnızca değişkenin adını yaz.
<!-- AIINFO:END -->
```

## 3. Her işten sonra güncelle

Güncellemeyi, kullanıcıya işin bittiğini söylemeden önce yap.

**Güncelleme gerektiren işler:** kod, yapılandırma, veritabanı şeması, bağımlılık veya altyapı değişikliği; alınan bir mimari karar; bulunan bir hata; denenip vazgeçilen bir yaklaşım; doğrulanamadan bırakılan bir iş.

**Güncelleme gerektirmeyenler:** yalnızca soru yanıtlamak ya da proje hakkında yeni bir şey öğretmeyen okumalar.

Adımlar:

1. Tarih ve saati sistemden al; tahmin etme. Unix'te `date "+%Y-%m-%d %H:%M"`, PowerShell'de `Get-Date -Format "yyyy-MM-dd HH:mm"`. Komut çalıştıramıyorsan kullanıcıya sor.
2. İlgili bölümü yerinde düzelt. Artık doğru olmayan bilgiyi sil ya da yeniden yaz; eskisinin yanına onunla çelişen yeni bir paragraf ekleme. Dosya güncel durumu anlatır, geçmiş ise değişiklik günlüğünde durur.
3. Yeni bir konu için yeni bölüm aç ve başlığın altına `> Eklendi: YYYY-MM-DD HH:MM` yaz. Var olan bölümü değiştirdiysen `> Güncellendi: YYYY-MM-DD HH:MM` yaz.
4. Değişiklik HIZLI ÖZET tablosundaki bir satırı etkiliyorsa o satırı da düzelt.
5. AÇIK KONULAR bölümüne yeni bulduğun sorunları ekle, çözülenleri kaldır.
6. DEĞİŞİKLİK GÜNLÜĞÜ tablosunun en üstüne tarih ve saatle tek satır ekle.
7. Dosyanın başındaki "Son güncelleme" satırını yenile.

## 4. Dosyayı ilk kez oluşturma

Önce projeyi tara: bağımlılık dosyaları, giriş noktaları, dizin yapısı, route, ekran ve model tanımları, ortam değişkeni adları, README ve mevcut kural dosyaları. Yalnızca kodda gördüğünü yaz. Büyük bir projede iskeleti, hızlı özeti ve mimariyi hemen yaz; konu bölümlerini o bölgede çalıştıkça doldur ve eksik kalanları AÇIK KONULAR bölümünde belirt.

İskelet:

```markdown
# AIINFO.md — Proje Bağlam Haritası

> Bu dosya, projeyi ilk kez gören bir yapay zekanın işe başlamadan önce okuması için tutulur.
> Her işten sonra güncellenir. Kodla çelişirse kod doğrudur.
> **Son güncelleme: YYYY-MM-DD HH:MM** — <tek cümleyle ne değişti>

---

## 0. HIZLI ÖZET (ÖNCE BURAYI OKU)

| Konu | Güncel durum |
|---|---|
| Uygulama | <ad, tür, sürüm ve kaynağı: `dosya:satır`> |
| Teknoloji | <dil, çatı, veritabanı> |
| Çalıştırma | <geliştirme ve canlı ortam nasıl ayağa kalkar> |
| Dokunma | <legacy, kırılgan ya da bilerek öyle bırakılmış yerler> |

---

## 1. PROJENİN TANIMI
## 2. MİMARİ
## 3. DİZİN YAPISI
## 4. <Konu bölümleri: API, veri modeli, ekranlar, ödeme, dağıtım; projede ne varsa>

---

## AÇIK KONULAR VE BİLİNEN HATALAR

### Kritik
### Orta
### Düşük

## DEĞİŞİKLİK GÜNLÜĞÜ

| Tarih ve saat | Değişiklik |
|---|---|
| YYYY-MM-DD HH:MM | <ne yapıldı, ilgili bölüm: §N> |

## HIZLI REFERANS

<Komutlar, önemli dosya yolları, ortam değişkenlerinin adları>
```

## 5. Yazım kuralları

- **Koddan hemen anlaşılmayanı yaz.** En değerli bilgi neden öyle yapıldığı, hangi kararın alındığı, neye dokunulmaması gerektiği, hangi kodun ölü olduğu ve neyin denenip bırakıldığıdır.
- **İddiayı kaynağıyla yaz.** Dosya yolu ve satır numarası ver: `backend/server.js:86-93`.
- **Doğrulamadığını belirt.** Çalıştırıp görmediğin bir şeyi "doğrulanmadı" diye işaretle; tahmini bilgi gibi yazma.
- **Uyarıları görünür kıl.** Tuzakları ve çelişkileri ⚠️ ile başlat.
- **Gizli değer yazma.** Parola, API anahtarı, token ve PIN yerine yalnızca değişkenin adını yaz. Dosya depoya girer ve başka araçlarla paylaşılır.
- **Bölüm numaralarını değiştirme.** Bölümler birbirine `§N` ile atıf yapar. Yeni konu bölümü sıradaki numarayı alır ve AÇIK KONULAR bölümünden önce eklenir. Son üç bölüm numarasızdır ve hep sonda kalır.
- **Dosyayı güncel tut, uzatma.** Bir bölüm artık yalnızca tarihsel ayrıntı taşıyorsa güncel durumu anlatan birkaç satıra indir.
- **Dil.** Mevcut dosyanın dilini koru; yeni dosyayı kullanıcının konuştuğu dilde yaz.