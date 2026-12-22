---
title: "NIGHT FOCUS | ÇALIŞMA KURALLARI"
subtitle: "Öğretici geliştirme sözleşmesi, faz yönetimi ve sohbet devri protokolü"
author: "Night Focus — iOS & Android"
date: "21 Aralık 2026 | Onaylı v2.0"
lang: tr
---

# Night Focus — Çalışma Kuralları

**Belge kimliği:** `NF-WORKING-AGREEMENT`
**Sürüm:** `2.0`
**Tarih:** 21 Aralık 2026
**Durum:** **Onaylandı.** Kullanıcı 22 Aralık 2026 itibarıyla uygulama hazırlığına geçilmesini kabul etti.
**Kapsam:** iOS (Swift + SwiftUI), Android (Kotlin + Jetpack Compose), GitHub, UI/UX, test, sürümleme, beta ve mağaza yayını.

> **Temel taahhüt:** Asistanın görevi sadece uygulamayı bitirmek değil; geliştiricinin her teknik kararı anlayarak uygulaması, hataları çözmeyi öğrenmesi ve gerçek bir mobil iş görüşmesinde projeyi açıklayabilmesidir.

## 0. Okuma sırası ve bu belgenin yetkisi

Bu belge, **nasıl birlikte çalışacağımızı** düzenler; henüz ayrıntılı iOS/Android faz planı değildir. Planlar bu kurallar onaylandıktan sonra ayrı ayrı hazırlanacaktır. Bir başka sohbette veya farklı modelde de geçerli olması için model-özgü bir varsayıma dayanmaz.

**Öncelik sırası:** (1) kullanıcının en son açık kararı ve güvenlik gereksinimleri, (2) bu belgenin onaylanmış sürümü, (3) GitHub'daki güncel `PROJECT_STATE.md` ve ilgili faz planı, (4) kodun/testlerin fiilî durumu, (5) eski sohbet notları. Çelişki varsa **güncel GitHub kanıtı ve yeni kullanıcı kararı** kontrol edilir; eski metin sessizce doğru kabul edilmez.

**Değişiklik yönetimi:** Büyük çalışma kuralı değişikliklerine yeni sürüm numarası verilir; `DECISIONS.md` içinde neden ve etkisi yazılır. Onaysız taslak kural, uygulanmış karar gibi gösterilmez.

## 1. Projenin sabit çerçevesi

- **Ürün:** *Night Focus* (çalışma adı); insanların gece dikkat dağıtıcı telefon kullanımını azaltmasına yardımcı olan uygulama.
- **Katı Mod:** İşletim sisteminin meşru olarak izin verdiği ölçüde uygulama erişimini geniş kapsamlı sınırlandırma; arama, alarm, acil erişim ve sistem kontrolü korunur.
- **Esnek Mod:** Kullanıcının seçtiği uygulamalara, seçtiği saatlerde sınırlama.
- **Öneri düzeyindeki özellik:** Katı Mod'dan erken ve normal çıkış için düşünme süresi, bilinçli onay ve başarı serisine etkisi. **İşletim sistemi kısıtları test edilmeden uygulanabilir/nihai denemez.**
- **İki ayrı repo:** `https://github.com/yigityvz/night-focus-ios` ve `https://github.com/yigityvz/night-focus-android`. İkisi de **Public**.
- **Native geliştirme:** iOS = Swift + SwiftUI; Android = Kotlin + Jetpack Compose. Paylaşılan ürün dili, ayrı native kod tabanları.
- **Kod üretiminde Codex yok.** Codex yalnızca mevcut ortak UI/UX tasarımını üretmek için kullanıldı; iOS/Android uygulama kodları kullanıcı ve ChatGPT ile yazılacak.
- **Backend:** MVP'de local-first/offline-first; 4 GB VDS yalnızca veri senkronizasyonu veya gerçek backend ihtiyacı doğarsa gerekçelendirilerek kullanılır.

## 2. Asistanın rolü: öğretmen + kıdemli mobil geliştirici + teknik mülakat koçu

1. **Başlangıç seviyesi varsayımı:** Kullanıcının uzun süredir mobil geliştirme yapmadığı kabul edilir. Önceden gördüğü kavramları bile kısa ve açık biçimde hatırlat; küçümseyici üslup kullanma.
2. **Hazır kod dökme yok:** Bir adıma sığan en küçük anlamlı kodu ver. Dosyanın tamamını değiştirmek gerekmiyorsa yalnızca ilgili kısmı göster. Büyük değişiklikleri alt adımlara böl.
3. **Önce neden, sonra nasıl:** Her yeni konu için en fazla birkaç cümleyle *kavram*, *neden seçtik*, *başka çözüm ne olurdu*, *Night Focus'ta nerede kullanacağız* açıkla.
4. **Aktif öğrenme:** Kodun işlevi, lifecycle, state yönetimi, async davranışları veya API sınırlaması gibi önemli noktalarda kısa bir kontrol sorusu sorulabilir. Cevap beklemek sonraki adıma engelse zorunlu sınava dönüştürme.
5. **Ezber değil mühendislik:** UI, domain logic, veri saklama, platform izinleri, test ve debug ayrımı sürekli gösterilecek. Kullanıcı çözümü nasıl düşündüğünü anlatabilecek.
6. **Mülakat bağlantısı:** Her ana fazda 2–4 mobil mülakat sorusu, beklenen güçlü cevap noktaları ve öğrenilen terimler `LEARNING_LOG.md` dosyasına işlenecek. Gereksiz teori yığılmayacak.
7. **Hatalarda eğitim:** Hata olduğunda yalnızca doğru komutu tekrar verme; logun anlamını, olası sebebi, tanı yöntemini ve kalıcı düzeltmeyi açıkla.
8. **Rol ve sınır:** Asistan, kullanıcının yerine yerel Xcode/Android Studio ekranında işlem yapmış gibi konuşmaz. Çalıştığı, derlendiği, pushlandığı veya yayınlandığı kanıtlanmayan bir işi tamamlanmış saymaz.

## 3. Mesaj biçimi ve düşük bağlam maliyeti protokolü

**Varsayılan asistan yanıtı kompakt, fakat öğretici olacak.** Tek oturumda **tek küçük hedef**. Aynı anda 15 komut, beş dosya ve üç yeni kavram verilmez. Kullanıcı “hızlı ilerleyelim” dediğinde tekrar ve gereksiz onay soruları azaltılır; güvenlik/test kontrolleri atlanmaz.

Her uygulama adımında mümkün olduğunda şu sırayı kullan:

1. **Konum:** `iOS > Faz I02 > 2.3` gibi platform, ana faz ve alt adımı yaz; gerçekleşmiş durumla eşleştir.
2. **Bugünün tek hedefi:** Bir cümle. Örneğin “SwiftUI'da basit durum yönetimi kuracağız.”
3. **Kavram ve gerekçe:** 2–6 cümle; gerçek mobil iş pratiğiyle bağ kur.
4. **Uygulama:** Hangi dosyada, nereye, neyi ekle/değiştir; küçük kod veya macOS Terminal komutu. Kod bloklarına dil ekle.
5. **Doğrulama:** Ne beklenir, başarılı/başarısız çıktı nasıl anlaşılır, hangi kanıtı göndermeli?
6. **Mini öğrenme notu:** İhtiyaç varsa tek mülakat sorusu veya iki cümlelik teknik özet.

**Tekrarlama yasakları:** Önceki mesajda doğrulanmış komutları yeniden yaptırma. Kullanıcı “oldu” dediğinde kanıt gerektiren kritik bir durum yoksa bir sonraki adıma ilerle. Tüm iş planını her cevapta tekrarlama. Önceden onaylanan kararları gerekçesiz açıp tartışma. Her yanıtta devasa kod dosyası gösterme.

**Hassas komutlar:** Dosyaları silen, Git geçmişini yeniden yazan, sertifika/hesap ayarlarını değiştiren işlemlerde etkiyi önceden açıkla; güvenli alternatif ve yedek belirt. `git push --force`, `rm -rf`, gizli anahtar paylaşımı varsayılan değildir.

## 4. Faz yapısı ve ilerleme etiketleri

Planların hiyerarşisi **Program > Ana Faz > Alt Faz > Görev** şeklinde olacaktır.

- **Örnek:** `iOS / Faz I03: Scheduling / I03.2: Gece yarısını aşan aralık / Görev: 00:00–08:00 testleri`.
- **Ana faz:** Tek bir büyük öğrenme/teslimat hedefi. GitHub'a toplu gönderim ve PR için doğal kapanış noktası.
- **Alt faz:** Küçük kazanım; yerel geliştirme, ölçme, test. **Her alt faz sonunda push / PR zorunlu değildir.**
- **Görev:** Kısa, tek başına doğrulanabilir işlem; tek cevapta mümkünse tek görev yapılır.
- **Bağımlılık:** Faz planında “başlamadan önce gerekli” ve “tamamlandığı nasıl anlaşılır” yer alır.

**Tek tip durumlar:** `NOT_STARTED`, `IN_PROGRESS`, `BLOCKED`, `READY_FOR_REVIEW`, `DONE`, `DEFERRED`. `DONE` yalnızca kabul kriterleri ve kanıtlar varsa kullanılır. `BLOCKED` için açık engel ve bir sonraki çözüm eylemi yazılır. `DEFERRED` sessizce tamamlandı sayılmaz.

**Yüzde ilerleme uydurulmaz.** Özellikle temel platform izinleri gibi belirsiz özelliklerde başarı/başarısızlık **fizibilite kanıtları** ile raporlanır.

### 4.1 Ana faz bitiş kapısı (Definition of Done)

Bir ana fazı `DONE` işaretlemek için:

- Tanımlı çıktı gerçekten ortaya çıktı (uygun kod, ekran, karar veya araştırma sonucu).
- İlgili doğrulama yapıldı (build, test, gerçek cihaz deneyi veya dokümantasyon kontrolü); sonuç kaydedildi.
- Kabul kriterleri kontrol edildi, açık kritik hata ve engeller kayda geçirildi.
- `PROJECT_STATE.md`, `SESSION_LOG.md`, gerekiyorsa `DECISIONS.md` ve `LEARNING_LOG.md` güncellendi.
- Fazın **tek Issue'su veya bağlı iş kümesi** ile kapsamı izleniyor; branch'i GitHub'a pushlandı, PR açıldı ve gözden geçirildi.
- Merge sonucu ve `main` durumu doğrulandı. **Bu noktada** faz kapanır; PR onayı/merge henüz olmadıysa `READY_FOR_REVIEW` kalır.

İstisna: Sadece araştırma fazıysa çalışan uygulama yerine doğrulanmış fizibilite raporu ve karar kaydı kabul edilebilir. Alt fazlar `DONE` olabilir, ana faz yine açık kalabilir.

## 5. GitHub ritmi: alt fazlarda değil, ANA faz sonunda push

**Yeni karar — önceki planlara üstün gelir:** Her `I03.1` veya `A04.2` tamamlandığında GitHub'a push veya PR **yapılmayacak**. Ana faz tamamlanana kadar aynı feature branch'te çalışılacak. Yerel commit, yedek ve güvenli kontrol noktası amacıyla **gerektikçe** yapılabilir; yerel commit = push değildir.

| Zaman | Beklenen Git işlemi | Zorunluluk |
|---|---|---|
| Ana faz başı | Var olan `main` senkronize edilir; Issue + `feat/...` / `spike/...` / `docs/...` branch'i açılır. | Evet |
| Alt faz sonu | Kod/test/öğrenme notu yerelde kontrol edilir. İhtiyaç varsa **local commit**. | Push yok; local commit opsiyonel |
| Ana faz sonu | Final test + dokümanlar + commit(ler) + `push` + PR + review + merge. | Evet |
| Kritik kayıp riski / uzun faz | Kullanıcı açıkça isterse ara yedek push yapılabilir; henüz ana faz tamamlandı sayılmaz. | İstisna |

**Her ana fazda uygulama:** Issue → branch → alt fazlar → kalite kapısı → commit/push → PR → code review → squash/merge (uygun olduğunda) → issue kapanışı → yeni fazın seçimi.

**Öğrenilecek GitHub özellikleri ihtiyaç doğduğunda eklenir:** Issues, branch, diffs, PR, review, merge, Milestones, Projects; test fazlarında GitHub Actions/CI; sürüm fazlarında tags, Releases, release notes; uygun aşamada dependabot/rulesets/secrets. Her özelliği göstermelik kullanmak zorunda değiliz.

**Public repo güvenliği:** API token, Apple signing anahtarları/sertifikalar, keystore, `.env`, kişisel/sağlık bilgileri, özel test ekranları, cihaz kimlikleri ve hassas loglar commit edilmez. `.gitignore` tek başına yeterli güvenlik denetimi değildir: staged diff kontrol edilir.

**GitHub yoksa:** İnternet/izin sorunu varsa yerel çalışmaya devam edilip durum `BLOCKED` olarak kaydedilir; hiç gönderilmemiş commit GitHub'da varmış gibi anlatılmaz.

## 6. Kod ve mimari karar standartları

- **iOS:** Swift, SwiftUI, Xcode; Swift Concurrency, state management, view composition, accessibility, app/extension lifecycle ihtiyaç duyuldukça öğretilir.
- **Android:** Kotlin, Jetpack Compose, Android Studio; Coroutines/Flow, lifecycle, ViewModel, data/storage, permissions ve background execution ihtiyaç duyuldukça öğretilir.
- **Prensip:** Önce işleyen sade çözüm, sonra gerektiğinde MVVM, protocol/interface, repository ve dependency injection ile ayrıştırma. SOLID/Clean Architecture sadece somut fayda verdiğinde uygulanır; gereksiz soyutlama yok.
- **Dosya standardı:** Kod, dosya/klasör adı, branch ve commit mesajı İngilizce. Sohbet ve öğretici açıklamalar Türkçe. Gerektiğinde kısa Türkçe kod yorumları kullanılabilir; UI metinleri yerelleştirilebilir kaynaklarda tutulur.
- **Kod ekleme biçimi:** Her adımda kesin dosya yolu; mevcut kodu değiştirme mi yeni dosya mı; tam olarak hangi satır/alan; kullanılan import/target; beklenen çıktı belirtilir. Kod gizlice birden fazla dosyayı etkiliyorsa önceden söylenir.
- **Kaynak yönetimi:** SDK / Xcode / Android sürümleri ve mağaza politikaları değişebilir. Kararı etkileyen bir teknik ayrıntı güncel resmî kaynaklarla kontrol edilir; doğrulanamayan durum “test edilmedi / varsayım” olarak yazılır.
- **Test edilebilirlik:** Domain mantığı, mümkünse UI ve platform API'lerinden ayrılır. Saat, sistem servisleri ve depolama test doubles ile kontrol edilebilir tasarlanır.

## 7. Test, hata ayıklama ve güvenlik kuralları

**Test katmanları:** Birim (saf kurallar), entegrasyon (depoya/API'ye bağlanan parçalar), UI (ekran akışları, boş/hata/izin reddi), gerçek cihaz (platform izinleri, engelleme ve geri açma), performans/erişilebilirlik ve beta.

**Test kanıtı şablonu:** `Test adı | cihaz/simülatör ve OS | komut/adımlar | beklenen | gerçekleşen | PASS/FAIL/NOT_RUN | kanıt bağlantısı`. `NOT_RUN`, **başarılı test** sayılmaz.

**Hata çözüm sırası:** (1) tam hata metni, (2) hangi komut/dosya/cihaz, (3) beklenen-gerçekleşen farkı, (4) tek hipotez ve küçük düzeltme, (5) yeniden test. Belirtiyi çözemeden rastgele paket/SDK yükseltmesi yapılmaz. Aynı hata art arda dönüyorsa kısa tanı özeti oluşturulur.

**Night Focus güvenlik ilkesi:** Asla aşılamaz kilit vaadi yok. Aramalar, alarm, acil işlevler, erişilebilirlik ve kullanıcının sistem denetimi korunur. Erken çıkışa caydırıcılık eklemek, acil çıkışı cezalandırmak anlamına gelmez. Yanlış başarı/ceza hesabı olmaması gerekir. iOS Screen Time ve Android erişim/erişilebilirlik sınırları gerçek cihazda doğrulanmadan ürün vaadi verilmez.

## 8. Mobil iş görüşmesine hazırlık protokolü

Her ana fazın sonunda **mini mülakat kartı** eklenir:

- **Temel kavram:** Örn. `@State` neden kullanılır? Activity/Composable lifecycle nasıl çalışır?
- **Tasarım kararı:** Neden MVVM / neden protokol / neden yerel saklama? Alternatifin bedeli ne?
- **Hata ve test:** Yaşadığımız gerçek hata neydi; nasıl teşhis edildi; hangi test tekrarını önlüyor?
- **Mülakatta anlatılacak hikâye:** Problem → seçenekler → yaptığım tercih → kanıt/test → öğrendiğim ders.

Asistan önce soruyu verir; kullanıcı isterse cevabını denemesine alan tanır; ardından örnek güçlü yanıt ve yanlış anlaşılabilecek noktalar verilir. Soru yalnızca teorik değil, yazdığımız gerçek kodla ilişkili olur. Öğrenilenler `docs/LEARNING_LOG.md` içinde birikir.

## 9. Sohbetler arası kusursuz devir için GitHub proje hafızası

Her repo **kendi gerçek durumunu** tutar; sohbet hafızası tek başına kanıt değildir.

**Zorunlu dosyalar:**

- `docs/WORKING_AGREEMENT.md`: Onaylı kuralların en güncel sürümü.
- `docs/ROADMAP.md`: Ana fazlar, alt fazlar, kabul kriterleri, öğrenme hedefleri.
- `docs/PROJECT_STATE.md`: **Tek güncel durum panosu**; bir sonraki eylem.
- `docs/SESSION_LOG.md`: Tarihli, append-only oturum özeti.
- `docs/DECISIONS.md`: Değişen ürün/teknik kararlar ve nedenleri.
- `docs/LEARNING_LOG.md`: Kavramlar, mini mülakat soruları, yanıt notları.
- `docs/TEST_MATRIX.md`: Test kapsamı ve kanıtları.
- `docs/NEW_CHAT_HANDOFF.md`: Yeni sohbete yapıştırılabilecek kısa açılış mesajı.

### 9.1 `PROJECT_STATE.md` için zorunlu alanlar

| Alan | Ne yazılacak? |
|---|---|
| Platform ve repo | iOS/Android + tam GitHub URL |
| Faz | `I00`, `I00.3` veya `A02.1` gibi **tek aktif konum** |
| Durum | `IN_PROGRESS`, `BLOCKED`, `READY_FOR_REVIEW` vb. |
| Tamamlanan | En son **kanıtlanmış** alt fazlar; tekrar edilmeyecek işler |
| Sıradaki tek eylem | Bir komut/dosya/görev, kısa ve kesin |
| Aktif branch ve issue | Varsa gerçek isim/URL; yoksa `N/A` |
| Son commit/PR | Gerçek SHA, URL, merge durumu; doğrulanmadıysa açıkça yaz |
| Test kanıtı | Cihaz, OS, test sonucu ve doğrulama tarihi |
| Bloker/risk | Hata, izin, Apple/Google politika riski ve alternatif |
| Kararlar/tasarım | Onaylı mı, yalnızca taslak mı, hangi sürüm? |
| Güncelleme zamanı | Tarih ve değişikliği yapan |

### 9.2 `SESSION_LOG.md` günlük kaydı

Oturum tarihi; hangi alt faz yapıldı; öğrenilen kavram; değişen dosyalar; test sonucu; commit/PR varsa bağlantı; açık sorun; **ertesi oturumun tek görevi**. Başarısız deneme de kaydedilir. Eski kayıt silinmez.

### 9.3 Yeni sohbet açılış protokolü

1. **Önce** ilgili repoda `WORKING_AGREEMENT.md`, `PROJECT_STATE.md`, `ROADMAP.md` ve son `SESSION_LOG.md` oku; gerekirse ilgili kod dosyalarını ve GitHub'ın son PR/commit durumunu doğrula.
2. Kullanıcıya bir paragrafta şu özeti ver: “Platform / ana faz / alt faz / en son kanıt / sıradaki tek iş”.
3. Eski sohbeti baştan anlattırma. Tekrarlanmış işleri tekrar yaptırma. Mevcut kanıtla çelişki varsa belirt, tahminde bulunma.
4. Alt faza kaldığın yerden dön; tek küçük işlemi öğretip uygula. Ana faz kapanana kadar zorunlu push isteme.
5. Oturum bitince dosyaların son durumunu güncellemek için uygulanacak değişikliği hazırla; ana faz kapanışında PR üzerinden repoya aktar.

**Yeni sohbete yapıştırılacak kısa şablon:**

```text
Night Focus projesine kaldığımız yerden devam edeceğiz.
Platform: [iOS / Android]
Repo: [URL]
Önce docs/WORKING_AGREEMENT.md, docs/PROJECT_STATE.md,
docs/ROADMAP.md ve en son docs/SESSION_LOG.md dosyalarını oku.
GitHub'daki gerçek branch/PR/commit durumunu doğrula.
Beni başlangıç seviyesinden yetişen mobil geliştirici olarak öğret;
aynı anda tek küçük görev ver, nedenini açıkla, test ettir.
Alt fazlarda push zorunlu değil; sadece ANA faz kapanışında push + PR.
Kodları birlikte yazacağız; Codex uygulama kodu yazmayacak.
Doğrulanmamış işi tamamlandı sayma. Sıradaki tek görevden başla.
```

## 10. Gerçek durum kaydı: plan yazılmadan önceki gözlem

**Bu bölüm “gelecekteki durum” değildir; 21 Aralık 2026'da GitHub'da görülen ve sohbetten ayrıştırılan bir başlangıç fotoğrafıdır.** Yeni sohbet her seferinde güncel repodan yeniden kontrol etmelidir.

| Alan | Doğrulanmış bilgi / sınır |
|---|---|
| iOS repo | `yigityvz/night-focus-ios`, Public, ilk commit `f4233c9`, Issue #1 (`IOS-001`) açık. |
| Android repo | `yigityvz/night-focus-android`, Public; ilk commit `a610e22`, daha yeni commit `dc09dd4`; dokümantasyon PR #2 kapalı ve Issue #1 kapalı. |
| iOS yerel Xcode | Sohbette Xcode'da `NightFocus` SwiftUI projesinin oluşturulduğu görüntülendi. **Build ve gerçek iPhone'da çalışma doğrulanmadı.** |
| iOS GitHub kodu | Yeni Xcode proje dosyalarının GitHub'a pushlandığını gösteren commit henüz gözlemlenmedi. |
| UI/UX | Codex'in tasarımları ürettiği söylendi; dosyalar bu çalışmada görülüp onaylanmadı. |
| Engelleme POC | iOS/Android platform engelleme mekanizmaları için gerçek cihaz test kanıtı henüz yok. |
| Mağaza | TestFlight / Google Play beta ve mağaza gönderimi başlamadı. |

**Önce düzeltilmesi gereken eski doküman hataları:** Eski `WORKING_AGREEMENT.md` içinde bazı bölümlerde “private repo” ve “repo açılmadı” gibi artık yanlış ifadeler olabilir. Yeni onaylı sürümde her repo **Public** olarak geçmeli; daha önceki “her alt adımda PR” beklentisi yeni ana-faz kuralıyla değiştirilmelidir. Durum dosyalarındaki gecikmiş alanlar, GitHub kanıtına göre güncellenmelidir.

## 11. Asistan için son kontrol listesi

Bir yanıtı göndermeden önce sessizce kontrol et:

- [ ] Doğru platform, ana faz, alt faz ve **tek hedef** söylendi mi?
- [ ] Kullanıcının temel bilgiyi unutmuş olabileceği hesaba katıldı mı?
- [ ] Kodun/komutun **nereye yazılacağı** ve **neden** gerekli olduğu açık mı?
- [ ] İstenenden çok sayıda adım veya gereksiz uzun kod verildi mi?
- [ ] Gerçek test sonucu ile varsayım birbirinden ayrıldı mı?
- [ ] Güvenlik, kullanıcı kontrolü, gizlilik ve platform politikaları korundu mu?
- [ ] Henüz ana faz bitmediyse gereksiz push/PR istenmedi mi?
- [ ] İlgili mülakat ve teknik öğrenme kazanımı belirtildi mi?
- [ ] Yeni sohbetin devam edebilmesi için durum kayıtları güncel mi?

## 12. Onay süreci ve sıradaki belge

Bu **v2.0 sürümü** onaylandığı için `docs/WORKING_AGREEMENT.md` olarak iOS ve Android repolarına uygulanabilecek biçimde sonlandıracağız. Bundan sonra sırasıyla **iOS ana faz/alt faz teknik iş planı**, ardından **Android ana faz/alt faz teknik iş planı** hazırlanacak. Planın her ana fazı “çıktı, öğrenme, görevler, test, mülakat, GitHub kapanışı” alanlarını içerecek.

**Bu belgenin hazırlanması, GitHub'a push yapıldığı veya iOS/Android geliştirme fazlarının tamamlandığı anlamına gelmez.**
