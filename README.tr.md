# Crunch Time

**Kazananı seyircinin telefonuyla seçtiği canlı çizim turnuvası.**

Oyuncu telefondan kaydolur, rastgele bir karakter görevi alır ve kâğıt üzerinde süreyle yarışır. Biten çizimler projeksiyondaki arenada dövüşür, salondakiler de canlı oy verir.

[Canlı site](https://crunchtime.izmircon.net) · [English README](README.md)

![Arenada karşı karşıya iki çizim, can çubukları, soru ve oylama QR kodu](docs/arena.jpg)

## Neden yaptım

İzmirCon'da bir çizim atölyesi yürütmüştüm. İnsanlar birlikte çizmeyi sevdi, ama çizimler duvara asılıp orada kaldı. Onları canlandırmak, izleyenleri de oyuna katmak istedim.

Atölyeyi bir dövüş oyununa çevirdim. 24 Ekim 2026'da canlı çalıştı:

| | |
|---|---|
| Katılımcı | yaklaşık 100 |
| Turnuvadaki çizim | 52 |
| Oynanan maç | 51 |
| Seyirci oyu | 635 |

Turnuva artık İzmirCon'un kalıcı bir parçası.

## Nasıl çalışıyor

1. **Kayıt.** Oyuncu adını yazar, "silah olarak spatula kullanan öfkeli İtalyan şef" gibi bir görev ve bir ek şart alır.
2. **Çizim.** Telefonda geri sayım başlar, varsayılan süre 15 dakikadır. Çizim kâğıda yapılır.
3. **Arenaya giriş.** Görevli çizimin fotoğrafını çeker ve yönetici panelinden ekler.
4. **Dövüş.** Her turda iki karakter hakkında komik bir soru sorulur. Gizli bir kural, *en çok* mu yoksa *en az* mı oy alanın can kaybedeceğini belirler.
5. **Şampiyon.** Ayakta kalan son çizim kazanır.

<img src="docs/vote.jpg" alt="Telefondaki oylama ekranı" width="260">

### Teknik taraf

- **Tek turnuva, çok ekran.** Projeksiyon, yönetici paneli ve bütün telefonlar aynı durumu okur. Her cihaz geri sayımını sunucu saatine göre düzeltir.
- **Cihaz başına tek oy.** `votes` tablosunun birincil anahtarı soru ve seyirciden oluşur. Fikrini değiştirenin oyu güncellenir, ikinci oy yazılmaz.
- **Kalabalık salona hazır.** Seyirci kimliği imzalı çerezle tutulur, durum bir saniyeliğine uçta önbelleğe alınır, telefonlar biraz rastgele aralıklarla sorar.
- **Az kişisel veri.** Uygulama telefon numarası, e-posta ya da soyad istemez.

**Kullanılanlar:** çatı ve derleme adımı olmadan düz JavaScript, HTML ve CSS; Cloudflare Pages Functions; Cloudflare D1 (SQLite).

## Hızlı başlangıç

[Node.js](https://nodejs.org) gerekir.

```bash
git clone https://github.com/Vubia/crunchtime-site.git
cd crunchtime-site

# Yerel veritabanını oluştur
npx wrangler d1 execute crunchtime-db --local --file=schema.sql

# Yerel gizli değerler: istediğini yaz
printf 'ADMIN_TOKEN=degistir\nVOTE_SECRET=uzun-rastgele-bir-metin-yaz\n' > .dev.vars

# Başlat
npx wrangler pages dev public
```

Wrangler'ın yazdığı adresi aç. Safari'de oy verilemezse Chrome ile dene: seyirci çerezi `Secure` işaretli.

## Kullanım

| Sayfa | Kim kullanır |
|---|---|
| `/` | Oyuncu: kayıt, görev ve geri sayım |
| `/admin` | Görevli: oyuncular, fotoğraflar, turnuva ve ayarlar. `ADMIN_TOKEN` ile girilir |
| `/arena` | Projeksiyon |
| `/vote` | Seyirci |
| `/poster` | Yazdırılabilir QR afişi |

Tek başına bir maç denemek için:

1. `/` sayfasından iki oyuncu kaydet.
2. `/admin` içinde ikisine de fotoğraf ekle.
3. Turnuva ağacını kur, sıradaki maçı seç ve soru sor.
4. Bir pencerede `/arena` açıkken diğerinde `/vote` üzerinden oy ver.

Çizim süresi, maç başına soru sayısı ve oy süresi panelin ayarlarından değişir.

## Katkı

Hata ve fikirler için [issue](https://github.com/Vubia/crunchtime-site/issues) açabilirsin. Kod değişikliği için repoyu çatalla, yukarıdaki adımlarla dene ve `main` dalına pull request aç.

Yeni görevler `functions/_lib/prompts.js`, yeni sorular `functions/_lib/questions.js` içinde. Çoğu ekleme tek satır sürer.

## Emeği geçenler

- [Aleks Ege Karatepe](https://github.com/Vubia): fikir, oyun tasarımı ve geliştirme
- [@Zamir-00](https://github.com/Zamir-00): İzmirCon alan adı kurulumu, imzalı seyirci çerezi, aynı anda yapılan yönetici işlemlerine karşı koruma ve önbellek
- QR kodları: Kazuhiko Arase, [QR Code Generator for JavaScript](http://www.d-project.com/) (MIT)
- Ekran görüntülerindeki çizimler, onları yapan İzmirCon katılımcılarına aittir
