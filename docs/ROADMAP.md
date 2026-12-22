# NIGHT FOCUS

## iOS geliştirme yol haritası

Swift • SwiftUI • Gerçek cihaz • App Store

NF-IOS-ROADMAP / v2.0 / 22 Aralık 2026

Çalışma Kuralları v2.0 ile uyumlu uygulama ve öğrenme planı. Amaç: güvenli, yayınlanabilir bir native iOS ürünü geliştirirken teknik mülakatlarda anlatılabilir mühendislik deneyimi kazanmak.

### Okuma kılavuzu

Her ana fazın kendi sayfası ve sabit kimliği vardır. Alt fazlar sırayla yürütülür; her alt faz bir veya birkaç küçük göreve bölünür. Bu belge yapılacakları tanımlar, gerçekleşmiş ilerleme kaydı değildir.

### Faz haritası

I00  |  Geliştirme ortamı ve ilk çalışan uygulama  ·  s. 3

I01  |  Screen Time fizibilitesi  ·  s. 4

I02  |  Ürün kapsamı ve UI/UX tasarım onayı  ·  s. 5

I03  |  Mimari ve uygulama iskeleti  ·  s. 6

I04  |  Yerel veri ve gece planlama motoru  ·  s. 7

I05  |  İzinler ve gerçek zamanlı kısıtlama motoru  ·  s. 8

I06  |  Onboarding ve günlük kullanıcı deneyimi  ·  s. 9

I07  |  Erken çıkış, geçmiş ve başarı serisi  ·  s. 10

I08  |  Kalite, otomasyon ve performans  ·  s. 11

I09  |  Dağıtım hazırlığı ve TestFlight  ·  s. 12

I10  |  App Store incelemesi ve canlı yayın  ·  s. 13

## Çalışma protokolü

Onaylı sözleşme: Night Focus Çalışma Kuralları v2.0. Eski roadmap ve çalışma sözleşmesiyle çelişen GitHub ritminde yeni karar geçerlidir.

### Her cevapta

Aktif faz/alt faz → bugünkü tek hedef → kısa kavram ve neden → kesin dosya yolu veya komut → beklenen çıktı → kullanıcıdan doğrulama. Kod İngilizce, açıklamalar Türkçe. Kullanıcı kodu kendisi yazar; Codex yalnız tasarım için.

### Alt faz kapanışı

Yerel test ve durum dosyası güncellemesi. Gerektiğinde local commit; push ve PR zorunlu değil. Yeni sohbete geçerken yerel değişiklikleri de aktar.

### Ana faz kapanışı

Issue ve branch → kabul kriterleri → test kanıtı → dokümanlar → commit/push → PR review → merge → main doğrulama. Merge öncesi READY_FOR_REVIEW; kanıt ve merge sonrası DONE. Her fazda 2–4 mülakat sorusu ve güçlü cevap noktaları LEARNING_LOG.md dosyasına eklenir.

### Durum ve mevcut başlangıç

Son doğrulanan uzak iOS commit f4233c9; Issue #1 açık. Xcode projesi yerelde oluşturuldu; feat/ios-foundation ekran görüntüsünde görüldü. Gerçek iPhone build henüz doğrulanmadı. İlk iş I00.1 ile yerel durumu kontrol etmek; ardından I00.2. Diğer fazlar NOT_STARTED.

### Durum etiketleri

NOT_STARTED / IN_PROGRESS / BLOCKED / READY_FOR_REVIEW / DONE / DEFERRED. Alt faz tamamlanabilir ancak ana faz merge olmadan kapanmaz. Bu planın numaralandırması yeni öneridir; eski roadmap ile eşleştirme ilk fazda yapılır.

### Güvenlik ve kapsam

Local-first, hesapsız MVP. VDS, ödeme, partner senkronizasyonu ve analitik zorunlu değil. Acil arama, alarm, erişilebilirlik ve cihaz sahibi kontrolü korunur. Katı Mod ancak gerçek cihazda kanıtlanan sınırlar içinde uygulanır.

## I00 | Geliştirme ortamı ve ilk çalışan uygulama

Ön koşul: Başlangıç; mevcut yerel proje korunur.

Öğrenilecekler: Xcode, Swift temelleri, signing, Git

### I00.1  Mevcut durumu doğrula

Repo kökünde git status -sb, git branch --show-current, git log -1 --oneline çalıştır. Xcode projesinin repo içinde olduğunu ve mevcut Issue #1 kapsamını kontrol et. Yeni proje oluşturma.

### I00.2  Gerçek iPhone kurulumu

Signing & Capabilities altında Team ve bundle identifier kontrol et. Developer Mode ve cihaz eşleştirmesini doğrula; cihazı seçip Cmd+R ile varsayılan ekranı aç. Minimum OS kararını ayrı kaydet.

### I00.3  Swift ve SwiftUI başlangıcı

let/var, türler, optional, struct, protocol, App, View, body, VStack ve modifier kavramlarını küçük Night Focus ekranında uygula. @State ile bir düğmenin ekranı değiştirmesini dene.

### I00.4  İlk test ve proje düzeni

Swift Testing veya mevcut test altyapısıyla basit bir test yaz; Xcode test navigator ve breakpoint kullan. README çalıştırma talimatlarını güncelle. Simulator uyumluluğunu ayrıca kontrol et.

### Kabul kriteri / Definition of Done

Gerçek cihazda build ve açılış kanıtı; ilk test sonucu; repo içinde Xcode dosyaları.

### Mülakat hazırlığı

Signing ile provisioning farkı nedir? SwiftUI body ne zaman yeniden değerlendirilir?

### GitHub kapanışı

Mevcut Issue #1 ve feat/ios-foundation doğrulanır; ilk kod PR’ı. Ortak ana faz kapanış protokolü uygulanır.

## I01 | Screen Time fizibilitesi

Ön koşul: I00; Apple hesabı ve fiziksel cihaz.

Öğrenilecekler: FamilyControls, ManagedSettings, DeviceActivity, entitlement, extension

### I01.1  Resmî API ve yetki araştırması

Individual authorization, Family Controls capability, development ve distribution entitlement ayrımını Apple belgelerinden doğrula. Üyelik veya onay engelini kaydet; dağıtım yetkisini erken talep etme yolunu incele.

### I01.2  İzin prototipi

AuthorizationCenter ile bireysel izin iste; async/await, do/catch ve izin reddi durumunu öğren. İzin verilmediğinde kullanıcıya açık durum göster.

### I01.3  Seçim ve shield

FamilyActivityPicker ile zararsız bir test uygulaması seç; opaque token kavramını öğren. ManagedSettingsStore ile geçici shield uygula ve temizle; arama ve alarmı etkileme.

### I01.4  Zamanlı engelleme deneyi

DeviceActivityMonitor extension oluştur; target üyeliği, entitlement ve gerekirse App Group yapılandır. Kısa test aralığında başlangıç/bitiş callback ve uygulama kapalıyken davranışı ölç.

### I01.5  Katı Mod sınırları

Kategori ve istisna davranışını güvenli küçük deneylerle araştır; Phone, Clock, acil erişim, izin iptali, kaldırma ve sistem kontrolü korunmalı. Tam cihaz kilidi veya saniye kesinliği vaat etme.

### I01.6  Go/no-go kararı

Gerçek cihaz sonuçlarını tabloya kaydet. Katı Mod tam uygulanamıyorsa güvenli kapsam öner ve kullanıcı onayı al. Distribution entitlement belirsizliğini ayrı izle.

### Kabul kriteri / Definition of Done

İzin, seçili uygulama shield ve geri açılma kanıtı; zamanlama deneyi; platform sınırları ve dağıtım riski yazılı.

### Mülakat hazırlığı

App extension neden ayrı süreçtir? Opaque token nedir? async/await hata yönetimi nasıl yapılır?

### GitHub kapanışı

Spike issue, deney raporu, karar kaydı ve PR. Ortak ana faz kapanış protokolü uygulanır.

## I02 | Ürün kapsamı ve UI/UX tasarım onayı

Ön koşul: I01 bulguları; mevcut Codex tasarımları.

Öğrenilecekler: HIG, design tokens, erişilebilirlik, kullanıcı akışı

### I02.1  Tasarım teslimini incele

Mevcut Figma/link/ekranları al; yeniden üretmeden ekran envanteri çıkar. Tasarımın platform API sınırlarına uymayan vaatlerini işaretle.

### I02.2  Akışları kesinleştir

Onboarding, izin, mod, uygulama seçimi, saat planı, Home, aktif oturum, erken çıkış, History ve Settings akışlarını çiz; izin reddi ve boş durumları ekle.

### I02.3  Tasarım sistemi

Renk, tipografi, spacing, ikon, component ve durum varyantlarını tanımla. Dark/light, Dynamic Type, VoiceOver, kontrast ve küçük iPhone ekranını kontrol et.

### I02.4  İçerik ve handoff

TR/EN metinleri, sistem izin açıklamaları, hata mesajları, tasarım sürümü ve export varlıklarını kaydet. Kullanıcı onayı olmadan nihai tasarım sayma.

### Kabul kriteri / Definition of Done

Onaylı ekran listesi, akışlar, tokenlar, erişilebilirlik ve tasarım bağlantısı.

### Mülakat hazırlığı

Native UI neden önemlidir? Dynamic Type ve VoiceOver nasıl desteklenir?

### GitHub kapanışı

Design handoff, ekran kabul kriterleri, milestone ve PR. Ortak ana faz kapanış protokolü uygulanır.

## I03 | Mimari ve uygulama iskeleti

Ön koşul: I00–I02; onaylı kapsam.

Öğrenilecekler: Swift, MVVM, Observation, DI, navigation, SPM

### I03.1  Domain modelleri

Routine, FocusMode, SessionStatus ve SessionOutcome için enum/struct tasarla; value/reference semantics, Codable, Equatable ve optional kavramlarını uygula.

### I03.2  Katmanlar ve bağımlılıklar

Features, Domain, Data, Platform, DesignSystem gibi sade klasörler kur. View ile iş mantığını ayır; protocol ve constructor injection ile fake servis kullan. Gereksiz Clean Architecture katmanları ekleme.

### I03.3  State ve concurrency

@State, @Binding, @Observable (minimum OS uygunsa), environment, @MainActor, Task ve cancellation farklarını küçük ekranla öğren. Alternatif ObservableObject yaklaşımını tanı.

### I03.4  Navigasyon ve tasarım bileşenleri

TabView, NavigationStack, sheet, reusable button/card ve renk kaynakları oluştur. Mock verilerle Home/History/Settings geçişlerini çalıştır.

### I03.5  Test ve bağımlılık yönetimi

Swift Package Manager mantığını öğren; ihtiyaç yoksa paket ekleme. Fake servis ile ViewModel/domain testi ve temel UI smoke testi yaz.

### Kabul kriteri / Definition of Done

Mock verili gezilebilir uygulama; ayrılmış iş mantığı ve testler.

### Mülakat hazırlığı

MVVM neyi çözer? Dependency injection ve protocol neden kullanılır? @State ile @Binding farkı?

### GitHub kapanışı

Mimari ADR, dosya yapısı ve review odaklı PR. Ortak ana faz kapanış protokolü uygulanır.

## I04 | Yerel veri ve gece planlama motoru

Ön koşul: I03; domain modelleri.

Öğrenilecekler: Calendar, DateComponents, persistence, migration, unit tests

### I04.1  Veri saklama kararı

UserDefaults/AppStorage küçük ayarlar; SwiftData veya dosya tabanlı saklama oturum geçmişi için değerlendir. Minimum OS, migration ve extension erişimini dikkate al; seçimi gerekçelendir.

### I04.2  Routine repository

CRUD ve doğrulama yaz; hata durumları, varsayılan değerler ve test için in-memory repository ekle. App Group gerekiyorsa yalnız gerekli veriyi paylaş.

### I04.3  Saat hesaplama

Yerel saat, tekrar günleri, 00:00–08:00 ve 23:00–07:00 aralıkları için saf hesaplama fonksiyonları yaz. Başlangıç gününün geceye nasıl bağlandığını belirle.

### I04.4  Sınır durumları

Eşit saat, çakışan rutin, DST ileri/geri, timezone değişimi, manuel saat değişimi ve yeniden başlatma beklentilerini belirle. Clock/Calendar bağımlılığını testte kontrol et.

### I04.5  Plan editörü

Saat/gün seçici, validasyon, kaydetme, düzenleme ve silme akışlarını bağla. Uygulama yeniden açıldığında planın kaldığını doğrula.

### Kabul kriteri / Definition of Done

Kalıcılık ve plan hesaplama testleri; hatalı giriş engeli; tekrar açılışta veri korunur.

### Mülakat hazırlığı

Date ile DateComponents farkı? UserDefaults ne zaman uygun değildir? Migration neden gerekir?

### GitHub kapanışı

Test matrisi, veri modeli kararı ve PR. Ortak ana faz kapanış protokolü uygulanır.

## I05 | İzinler ve gerçek zamanlı kısıtlama motoru

Ön koşul: I01 go kararı, I04.

Öğrenilecekler: DeviceActivity, ManagedSettings, lifecycle, state machine

### I05.1  Platform adapter

İzin, seçim ve shield işlemlerini protocol arkasına al. Test fake’i ve gerçek adapter oluştur; izin durumunu foreground dönüşünde yeniden kontrol et.

### I05.2  Esnek Mod

Seçilen uygulama tokenlarını güvenli yerel sakla; plan başında shield, sonunda temizleme uygula. Boş seçim ve izin reddini yönet.

### I05.3  Katı Mod

Yalnız I01’de kanıtlanan kategori/istisna kapsamını uygula. Kullanıcıya gerçek sınırları açıkla; acil erişim ve alarm için doğrulanmamış geniş engelleme yapma.

### I05.4  Scheduler ve extension

DeviceActivity schedule kaydetme, güncelleme, iptal ve monitor callback işlemlerini bağla. Extension ve app arasında minimum ortak veri, idempotent start/end ve çakışma yönetimi kur.

### I05.5  Durum uzlaştırma

Scheduled, Active, Completed, Interrupted, PermissionRevoked ve Unknown durumlarını modelle. Foreground, reboot ve geciken callback sonrası mevcut durumu yeniden değerlendir.

### I05.6  Fiziksel cihaz testi

Kısa oturum, ekran kapalı, app kapalı, izin iptali, zaman değişimi, plan silme ve erişim restorasyonunu test et. Başarısızlıkta güvenli geri açma yolunu doğrula.

### Kabul kriteri / Definition of Done

Her iki modun onaylı kapsamı gerçek cihazda çalışır; güvenli geri açma ve hata senaryoları kanıtlanır.

### Mülakat hazırlığı

Background execution neden garanti değildir? Idempotency nedir? App Group ne işe yarar?

### GitHub kapanışı

Enforcement PR, gerçek cihaz test kanıtları ve risk güncellemesi. Ortak ana faz kapanış protokolü uygulanır.

## I06 | Onboarding ve günlük kullanıcı deneyimi

Ön koşul: I02–I05.

Öğrenilecekler: SwiftUI forms, navigation, localization, accessibility

### I06.1  Onboarding ve izin ekranı

İlk açılış, izin gerekçesi, izin reddi ve tekrar deneme akışlarını bağla; kullanıcıyı zorlamadan sistem ayarına yönlendir.

### I06.2  Mod ve plan akışı

Katı/Esnek farkını gerçek yeteneklerle anlat; picker ve plan editörünü bağla. Kaydetmeden önce özet göster.

### I06.3  Home ve aktif oturum

Bir sonraki plan, kalan süre ve aktif durumları göster. Timer yalnız görüntüleme için; gerçek engelleme scheduler üzerinden yürür. Hata ve bilinmeyen durumları görünür yap.

### I06.4  Settings ve destek

İzin durumu, rutin düzenleme, dil, gizlilik ve yardım; güvenli çıkış ve veri silme davranışını ekle.

### I06.5  UI kalite kontrolü

String Catalog, VoiceOver etiketleri, Dynamic Type, Reduce Motion, dark/light, küçük/büyük ekran ve klavye davranışını test et.

### Kabul kriteri / Definition of Done

Onboarding’den aktif oturuma ve ayarlara kadar gerçek verili akış; erişilebilirlik kontrolü.

### Mülakat hazırlığı

SwiftUI navigation state nasıl yönetilir? Timer neden scheduler değildir?

### GitHub kapanışı

Ekran görüntüleri, UI testleri ve PR. Ortak ana faz kapanış protokolü uygulanır.

## I07 | Erken çıkış, geçmiş ve başarı serisi

Ön koşul: I05–I06; ürün onayı.

Öğrenilecekler: State machine, persistence, business rules

### I07.1  Çıkış sözleşmesi

Normal erken çıkış için önerilen 60 saniye ve bilinçli onayı kullanıcıyla kesinleştir. Acil çıkış gecikmesiz; sistem izin iptali engellenmez.

### I07.2  Taahhüt akışı

İptal edilebilir bekleme, foreground dönüşü ve tekrar tıklama davranışını tasarla. Süre hesabını test edilebilir yap; arka planda garanti iddiası yok.

### I07.3  Oturum sonucu

Completed, VoluntaryExit, Interrupted ve Unknown ayrımını uygula. Aynı oturum iki kez yazılmasın; belirsiz veya acil çıkışa otomatik ceza verme.

### I07.4  History ve streak

Geçmiş geceleri yerel göster; gönüllü erken çıkışın yalnız onaylı seri kuralını etkilemesini sağla. Geçmiş başarıları silme; uyku ölçtüğünü iddia etme.

### I07.5  Kural testleri

Gece yarısı, çift callback, iptal, izin iptali, acil çıkış, bilinmeyen sonuç ve seri sıfırlama testleri yaz.

### Kabul kriteri / Definition of Done

Onaylı çıkış akışı ve tutarlı geçmiş; acil erişim güvenli; seri testleri geçer.

### Mülakat hazırlığı

State machine neden faydalıdır? Race condition ve duplicate event nasıl yönetilir?

### GitHub kapanışı

Ürün karar kaydı, domain testleri ve PR. Ortak ana faz kapanış protokolü uygulanır.

## I08 | Kalite, otomasyon ve performans

Ön koşul: I00–I07.

Öğrenilecekler: Swift Testing, XCTest/XCUITest, Instruments, CI

### I08.1  Test stratejisi

Test matrisiyle unit, integration, UI ve gerçek cihaz kapsamını eşleştir. Fake clock/repository/platform adapter kullan; başarısız testin nedenini açıkla.

### I08.2  UI otomasyonu

Onboarding, izin reddi mock’u, plan kaydetme, mod seçimi ve geçmiş akışlarını XCUITest ile çalıştır. Sistem izinlerini otomatik testle kanıtlanmış sayma.

### I08.3  Gerçek cihaz regresyonu

Farklı desteklenen OS ve ekranlarda izin, alarm, arama, erişim restorasyonu, reboot, timezone ve düşük pil senaryolarını dene. Cihaz yoksa NOT_RUN kaydet.

### I08.4  Performans ve güvenlik

Instruments ile Time Profiler, Allocations ve enerji davranışını incele; gereksiz timer ve task’ları azalt. Logger ile hassas token/veri sızdırmayan loglar oluştur.

### I08.5  GitHub Actions

macOS runner, Xcode sürümü ve simulator hedefini doğrula; build/test workflow ve sonuç artifact’ı ekle. Signing secret’larını public repo’ya koyma. CI maliyet/limitlerini kontrol et.

### I08.6  Release gate

Kritik güvenlik hatası, kalıcı shield, izin dışı veri, crash veya ciddi pil sorunu varsa yayını durdur. Açık bug’ları önceliklendir.

### Kabul kriteri / Definition of Done

Kritik testler PASS, CI kanıtı veya belgeli engel; release blocker yok.

### Mülakat hazırlığı

Unit ve UI test farkı? Memory leak nasıl bulunur? CI neden kullanılır?

### GitHub kapanışı

Actions, test artifacts, rulesets uygunluğu ve kalite PR’ı. Ortak ana faz kapanış protokolü uygulanır.

## I09 | Dağıtım hazırlığı ve TestFlight

Ön koşul: I08; dağıtım entitlement ve üyelik.

Öğrenilecekler: Signing, Archive, App Store Connect, beta, privacy

### I09.1  Hesap ve yetki kontrolü

Apple Developer Program üyeliği, App ID, bundle ID, distribution entitlement ve extension provisioning doğrula. Onay yoksa BLOCKED; geçici bypass yok.

### I09.2  Sürüm ve archive

Marketing version/build number, Release configuration ve signing kontrolü; Xcode Archive ve Validate App. Gerçek archive sonucu kaydet.

### I09.3  App Store Connect kaydı

Uygulama adı uygunluğu, SKU, kategori, yaş derecelendirmesi, destek ve gizlilik URL’leri; gerekli sözleşme ve hesap ayarlarını kontrol et.

### I09.4  Gizlilik ve metadata

Gerçek veri akışına göre App Privacy cevapları, gerekli privacy manifest/required reason API denetimi, ikon, ekran görüntüsü, açıklama ve review notları hazırla. Sağlık tedavisi veya aşılamaz kilit iddiası yok.

### I09.5  TestFlight

Build yükle; internal test, gerekirse external beta review ve tester grubu. Feedback, crash ve izin/engelleme sorunlarını issue olarak takip et.

### I09.6  Beta düzeltmeleri

Tekrarlanabilir bug raporu, regresyon testi ve yeni build; kritik hata kalmadığını ve test sonuçlarını kaydet.

### Kabul kriteri / Definition of Done

Dağıtım yetkisi, doğrulanmış archive, TestFlight build ve beta kabul kriterleri.

### Mülakat hazırlığı

Development ve distribution signing farkı? Version/build number farkı?

### GitHub kapanışı

Beta milestone, sürüm notları ve PR; uygun tag/release. Ortak ana faz kapanış protokolü uygulanır.

## I10 | App Store incelemesi ve canlı yayın

Ön koşul: I09; beta kabulü.

Öğrenilecekler: App Review, release management, monitoring

### I10.1  Son mağaza kontrolü

Güncel App Review Guidelines, SDK gereksinimi, privacy ve Screen Time dağıtım şartlarını resmî kaynaklardan yeniden doğrula. Metadata ile gerçek davranış eşleşsin.

### I10.2  Review gönderimi

Doğru build seç; reviewer için izin ve mod test adımlarını, sınırlamaları ve destek iletişimini yaz. Export compliance ve diğer gerekli beyanları gerçek duruma göre doldur.

### I10.3  İnceleme sonucu

Reddedilirse gerekçeyi kaydet, policy ile karşılaştır, kapsam veya kod düzeltmesini test et ve yeniden gönder. Onay beklerken yayınlandı deme.

### I10.4  Canlıya alma

Kullanıcı onayıyla release seçeneğini uygula; mağaza sayfasının erişilebilirliğini ve indirilen sürümü doğrula. İlk kurulum ve kritik akışı tekrar test et.

### I10.5  Yayın sonrası bakım

Crash/feedback takibi, bug triage, hotfix branch, sürüm notu ve yeni testler. App Store sürüm geri alma garantisi yok; düzeltme sürümü planla.

### I10.6  Portföy ve mülakat

README’ye mimari diyagram, ekranlar, test ve teknik kararlar ekle; hassas veri yok. Projeyi problem–karar–uygulama–kanıt şeklinde 2 dakikada anlatmayı çalış.

### Kabul kriteri / Definition of Done

App Store’da erişilebilir gerçek sürüm ve yayın sonrası smoke test; bakım planı.

### Mülakat hazırlığı

Review reddi nasıl yönetilir? Hotfix ve regression test nedir? Projenin en zor teknik kararı neydi?

### GitHub kapanışı

v1.0.0 tag, GitHub Release, release notes ve bakım backlog’u. Ortak ana faz kapanış protokolü uygulanır.

## Yeni sohbet devir paketi

Her oturum sonunda yerel docs/PROJECT_STATE.md güncellenir. Ana faz bitene kadar uzak repo geride kalabilir; yeni sohbet yalnız GitHub’a bakarak yerel ilerlemeyi yok saymamalıdır.

### Zorunlu durum alanları

Tarih; repo; aktif ana/alt faz; durum; tamamlanan alt fazlar ve kanıt; sıradaki tek görev; branch; issue; son yerel ve uzak SHA; git status; değişen dosyalar; test cihazı/OS ve sonuç; bloker; tasarım/karar sürümü.

### Dosya düzeni

WORKING_AGREEMENT.md: onaylı kurallar. ROADMAP.md: bu plan. PROJECT_STATE.md: güncel durum. SESSION_LOG.md: tarihli oturumlar. DECISIONS.md: karar ve alternatifler. LEARNING_LOG.md: kavram ve mülakat. TEST_MATRIX.md: test kanıtları. NEW_CHAT_HANDOFF.md: açılış metni.

### Yeni sohbete kopyalanacak metin

Night Focus iOS projesine devam ediyoruz. Onaylı çalışma kuralları v2.0 ve iOS roadmap v2.0 geçerli. Önce paylaştığım güncel PROJECT_STATE, son SESSION_LOG ve git status çıktısını oku. GitHub ile yerel durumu karşılaştır; tamamlanan işi tekrar yaptırma. Aktif alt fazı ve sıradaki tek görevi söyle. Öğretici şekilde küçük adımlarla ilerle; kodun nedenini, dosya yolunu ve testini açıkla. Yalnız ana faz sonunda push/PR yap.

### Kanıt ve kaynak kontrolü

Apple belgeleri: developer.apple.com/documentation/familycontrols ; /managedsettings ; /deviceactivity ; /swiftui ; /xcode ; developer.apple.com/app-store/review/guidelines/ ; developer.apple.com/help/app-store-connect/ . API ve mağaza koşulları ilgili fazda güncel olarak doğrulanacaktır. Bu plan güncel politika onayı veya entitlement garantisi değildir.

Repo: https://github.com/yigityvz/night-focus-ios
