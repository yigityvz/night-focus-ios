# NIGHT FOCUS | iOS Native Geliştirme İş Planı

**Sürüm:** 1.1 · **Tarih:** 27.11.2026 · **Durum:** Planlandı, geliştirme başlamadı  
**Stack:** Swift, SwiftUI, Swift Concurrency, FamilyControls, DeviceActivity, ManagedSettings, ManagedSettingsUI, App Groups, XCTest / Swift Testing, Xcode, TestFlight  
**Bağımlılık:** `WORKING_AGREEMENT.md`, `DESIGN_HANDOFF.md`, `PROJECT_STATE.md`

## 1. iOS ürün sözleşmesi ve gerçekçi vaat

Katı Mod, izin verilmiş kapsam dışında kalan uygulamalara **Screen Time shield** uygulamayı hedefler; iPhone'un ana ekranını tam anlamıyla Phone + Clock'a dönüştürmek veya işletim sisteminin tüm kullanımını kilitlemek mümkün kabul edilmez. Esnek Mod, kullanıcının sistem seçicisinden seçtiği uygulama ve kategorileri kısıtlar. Kullanıcı kendi cihazındaki yetkileri yönetebilir. Phone, Clock, acil durumlar, erişilebilirlik ve desteklenen sistem uygulamaları için davranış **fiziksel iPhone üzerinde doğrulanmadan** ürün vaadi yapılmaz.

Screen Time API'nin `FamilyControls` yetkisi gerekir; dağıtım için Apple Developer hesabından **Family Controls distribution entitlement** talep edilmesi gerekir; ilgili extension target'larının yetkileri ayrı kontrol edilecektir. Simulator yalnız UI/test yardımcı aracıdır; Screen Time engelleme testinin yerine geçmez.

Apple dokümantasyonuna göre `DeviceActivityMonitor` callback'leri cihaz kullanım anına bağlı çalışabilir. Tam olarak 00:00:00'da ekran kapalıyken gerçekleşecek arka plan davranışı garanti edilmez. Kullanıcının cihazı yeniden kullanmaya başladığında doğru kısıtlama durumuna ulaşması test edilir.

**Katı Mod çıkışı:** Kullanıcı uygulamamızın içinde normal erken çıkışı başlatabilir; 60 saniyelik düşünme + onay + geceyi 'erken sonlandırıldı' sayma hedeflenir. `ShieldActionDelegate` ile doğrudan herhangi bir uygulamayı açan veya uzun özel ekrana geçen tam serbest bir UI varsayılmaz. Gerekirse shield üzerindeki buton daha sade kalır; normal çıkış ana uygulamadan yapılır.

## 2. Öğrenme yolu: hatırlanan bilgi varsayılmayacak

Her modülde: kavramın sade anlatımı → 5–15 satırlık izole örnek → gerçek modül → hata yakalama → test → GitHub PR → kullanıcının kendi sözleriyle 3 maddelik tekrar. iOS'a özgü konular: Swift `struct/class`, optional, protocol, error handling, async/await, `@MainActor`, `Observable` / ViewModel yaklaşımı, SwiftUI state, dependency injection, App lifecycle, extension lifecycle, entitlement, local storage ve CI.

**Mimari başlangıç:** Feature-first klasörler; `Presentation` (View + ViewModel), `Domain` (UseCase, policy, model, protocol), `Data` (repositories), `Platform` (Screen Time adapters). Başlangıçta çok katmanlı framework/modül bölünmesi yok. iOS API çağrıları `ScreenTimeControlling` gibi arayüzler arkasında tutulur, böylece unit test mümkündür. Extension dosyaları Xcode target gerekliliklerine göre ayrı.

Önerilen ağaç (taslak):

```
NightFocus/
  App/
  Core/{DesignSystem,Models,Time,Logging}
  Features/{Onboarding,Home,Routines,Modes,Commitment,History,Settings}
  Domain/{Protocols,UseCases,Policies}
  Data/{Local,Repositories}
  Platform/{FamilyControls,DeviceActivity,ManagedSettings}
  Extensions/{DeviceActivityMonitor,ShieldConfiguration,ShieldAction}
  Tests/{Unit,Integration,UITests}
```

## 3. Faz ve bağımlılık haritası

| Faz | Başlık | Önkoşul | Çıkış kanıtı |
|---|---|---|---|
| I00 | Xcode + GitHub ortamı | G0 | Build, ilk PR |
| I01 | Screen Time fizibilite | I00 | Gerçek iPhone shield videosu |
| I02 | UI iskeleti + tasarım sistemi | G3, I01 | Ekran akışı UI test |
| I03 | Domain / gece planlama motoru | I02 | Gece yarısı unit testleri |
| I04 | İzinler + uygulama seçimi | I03 | Picker, izin hata akışı |
| I05 | DeviceActivity zamanlama | I04 | Tekrar eden gecelik test |
| I06 | Katı / Esnek enforcement | I05 | Mod bazlı gerçek cihaz testleri |
| I07 | Taahhüt ve çıkış | I06 | 60 saniye + güvenli çıkış kanıtı |
| I08 | Kalıcılık / hata kurtarma | I07 | Reboot, timezone ve izin matrisi |
| I09 | Geçmiş / gizlilik | I08 | Kayıt doğruluğu, veri silme |
| I10 | Otomasyon / kalite | I09 | CI + smoke + accessibility |
| I11 | TestFlight beta | I10 | Beta geri bildirimleri ve düzeltmeler |
| I12 | App Store teslimi | I11, entitlement | Review sonucu / release tag |
| I13 | Yayın sonrası bakım | I12 | Triaged issues, hotfix rehberi |

Aşağıdaki sıra bir öğrenme ve teslimat planıdır. I01 başarısızsa I02'den önce ürün taahhütleri ve ekranlar güncellenir. Her faz ayrıca ortak G kapılarına bağlıdır.

## I00 — Geliştirme ortamı ve kaynak kontrolü

**Amaç:** Xcode projesinin nerede olduğunu, simulator ile gerçek cihaz farkını, provisioning ve git akışını öğrenmek.

**Uygulama:** Xcode sürümü/Swift toolchain ve developer team kontrolü; yeni SwiftUI app target, deployment target kararı (gerçek cihaz & SDK uyumluluğuna göre); basit `Hello, Night Focus` ekranı; `.gitignore`, README, derleme, commit. Bundle ID kalıcı markaya karar verilene kadar kontrollü seçilmeli.

**Öğren:** Swift program giriş noktası, `@main`, View yapısı, Xcode schemes, signing, `git status/add/commit/push`, branch vs commit vs PR.

**Test:** Debug build simulator'da açılır, gerçek cihazda temel build denenir; kurulum adımları kayıt edilir.

**GitHub:** `IOS-001` issue, `feat/ios-foundation` branch, ilk PR, ekran görüntüsü ve build çıktısı, `PROJECT_STATE` güncellemesi.

**Kabul:** Proje repo içinden açılıp tek komut / Xcode run ile çalışır; kurulum yönergesi başkasınca tekrarlanabilir.

## I01 — Screen Time fizibilite spike (erken kritik kapı)

**Amaç:** Ekran tasarımına yoğunlaşmadan API'nin gerçek yeteneklerini kanıtlamak.

**Uygulama:** Family Controls capability, `AuthorizationCenter.requestAuthorization(for: .individual)`; `FamilyActivityPicker` ile bir uygulama seç; `ManagedSettingsStore.shield.applications` ile engelle; kaldırt; DeviceActivity interval test; `.all(except:)` kategorilerinin davranışını temel sistem işlevleri için kontrollü test et; Shield UI ve button sınırlarını test et. Distribution entitlement başvurusunun gereken target'larını belirle.

**Öğren:** iOS entitlements, kullanıcı yetkisi, opaque token, App Extension/host App farkı, sistem shield, Apple dağıtım yetkisi.

**Test:** Gerçek iPhone, iOS sürümü, cihaz saati, izin ekranı ve engellenen uygulama videosu; izin reddi/revoke; kapsamlı engelleme istisnaları; cihazın sistem işlevlerine erişim. Kayda `POC_IOS.md` yaz.

**GitHub:** `spike/ios-screen-time`, `type:spike` Issue, bulgular ve 'kanıtlandı / belirsiz / mümkün değil' matrisi, ADR-0002 kararı.

**Kabul:** Seçilen 1 uygulama engellenir ve kaldırılır veya başarısızlık açıkça kanıtlanıp alternatif kapsam kararlaştırılır. 'Katı mod çalışır' demek için yeterli değildir.

## I02 — Ortak tasarıma uygun SwiftUI UI iskeleti

**Amaç:** Figma/Codex tasarımını *kod üretmeden*, bileşenlerine ayırıp SwiftUI'da kendi elimizle uygulamak.

**Uygulama:** Colors/typography/spacing tokens; `PrimaryButton`, `ModeCard`, `StatusBanner`, `RoutineTimeRow` gibi bileşenler; Home, Mode Selector, Routine Editor, Permissions ve Settings navigasyon iskeleti; light/dark ve dynamic type.

**Öğren:** SwiftUI layout, navigation, `@State`, binding, View composition, preview, native sheet, localization.

**Test:** Ekranların boş/loading/permission denied durumları; küçük ekran, Large Text, VoiceOver; snapshot ya da UI smoke test.

**GitHub:** `feat/ios-design-system`, UI ekranları screenshot, `design` label, design-review PR.

**Kabul:** Kullanıcı gerçek kısıtlama başlamadan rutin oluşturma akışını maket state ile tamamlayabilir.

## I03 — Domain modeli ve gece zaman motoru

**Amaç:** Zaman kurallarını UI ve Apple API'sinden bağımsız güvenilir saf mantık olarak yazmak.

**Uygulama:** `Routine(id, mode, startLocalTime, endLocalTime, weekdays, enabled)`, `Session`, `SessionOutcome`, `ExitReason`, `PermissionState` modelleri; gece yarısı kesişimi; tekrar günlerini başlangıç gününe göre yorumlama; aktive / bitiş hesaplama; aynı aralık/çakışma doğrulama; injectable `Clock`.

**Öğren:** Swift enum, value semantics, protocol, dependency injection, test doubles, timezone, `Calendar` ve `DateComponents`.

**Test:** 23:59->00:01, 00:00->08:00, hafta içi/hafta sonu, DST atlama ve geri alma, timezone değiştirme, aynı gün başlangıç-bitiş; uç örnekler için birim test.

**GitHub:** `feat/ios-scheduling-domain`, unit test workflow başlangıcı, PR'de test tablosu.

**Kabul:** Zaman hesaplarının sonucu gerçek zamandan bağımsız deterministik testlerde doğrulanmıştır.

## I04 — İzin ve uygulama seçim akışı

**Amaç:** İzinlerin güvenli, anlaşılır, geri alınabilir olmasını sağlamak.

**Uygulama:** İzin gereksinimi ekranı; authorization state; `FamilyActivityPicker`; seçilen opaque application/category tokens saklama yöntemi (App Group veri paylaşımı gereksinimiyle); izin verilmediyse alternatif deneyim; gizlilik açıklamaları.

**Öğren:** Permission lifecycle, user consent, `Codable`, local persistence, App Groups, dependency boundaries.

**Test:** İlk kurulum, tekrar yetki, reddetme, revocation, app picker cancel, boş seçim, reset, reinstall; hassas verinin loglara yazılmaması.

**GitHub:** `feat/ios-authorization-picker` + PR, izin ekranı kayıtları.

**Kabul:** Kullanıcı izin vermeden gerçek kısıtlama aktifmiş gibi gösterilmez; yeniden izin verme akışı anlaşılır.

## I05 — DeviceActivity programlayıcısı

**Amaç:** Uygulama açık olmasa bile desteklenen sistem mekanizmasıyla gecelik programı izlemek.

**Uygulama:** `DeviceActivityCenter.startMonitoring`; `DeviceActivitySchedule` ve monitor extension; `intervalDidStart` / `intervalDidEnd` olayları; ortak durum bilgisini App Groups üzerinden paylaşma; çakışan rutinlerin işlenme stratejisi; program değişikliklerinde eski monitoring'i kapatma.

**Öğren:** App Extension lifecycle, background scheduling limits, extension crash/log diagnostics, state synchronization.

**Test:** 2 dakika sonraya planla, ekran kilitliyken/sistem kullanılırken, uygulama force quit, tekrar eden aralık, eski program düzenleme; dakikalık gecikmeyi gerçek ölç ve raporla (tam zaman garantisi yok).

**GitHub:** `feat/ios-deviceactivity` PR, test videosu ve log özetleri.

**Kabul:** Başlangıç/bitiş, test edilen cihaz ve koşullarda beklenen davranışı gösterir; kısıtlar açık belgelenir.

## I06 — Katı/Esnek engelleme ve shield görünümü

**Amaç:** Modlara göre farklı seçki politikaları ve erişim kısıtlamaları uygulamak.

**Uygulama:** `ScreenTimeController` adapter; esnekte seçilen token'lar, katıda destekleniyorsa `.all(except: ...)`; `ShieldConfigurationDataSource` ile platform izinli özelleştirme; Phone/Clock/sistem uygulamaları ve web domain kısıtlarının sınırlarını belgelemek; korunması gereken erişimlere dokunmamak.

**Öğren:** Strategy pattern, platform abstraction, app/category token semantics, UI extension design limitations.

**Test:** Modlar arası değişim, allowlist, uygulama dışı/harici browser, install edilen yeni app, sistem uygulamaları, yanlışlıkla kendi uygulamasını engelleme; gerçekten engellenenlerin listesi.

**GitHub:** `feat/ios-mode-enforcement`, ADR 'Strict Mode support matrix'.

**Kabul:** Yayın metninde hangi uygulamaların engellenebildiği ölçülmüş ve kanıtlanmış; garanti edilmemiş 'tam kilit' vaadi yok.

## I07 — Taahhüt / erken çıkış / güvenli erişim

**Amaç:** Dürtüsel çıkışı zorlaştırmak ama güvenliği ve cihaz sahibinin kontrolünü korumak.

**Uygulama:** Uygulama içindeki 60 saniye bekleme + nedeni seçme/yazma + ikinci onay; durumlara göre erişimi yeniden açma; o gecenin sonucu `earlyExit`, `completed`, `unverified`; shield action'un sınırlamalarına uygun alternatif kopya; time-dependent test clock.

**Öğren:** state machine, cancellation, time-based UI, monotonic timer kavramı, accessible dialog, debouncing.

**Test:** beklerken arka plana gitme, uygulamayı kapatma, çoklu onay, telefon yeniden başlatma, acil erişim, kullanıcı izin iptali, eksik event; yanlış ceza verilmediğini test et.

**GitHub:** `feat/ios-commitment`, PR’de güvenlik değerlendirmesi ve test videosu.

**Kabul:** Normal gönüllü çıkış kayıtlı; acil ve teknik hata durumları cezalandırılmıyor; uygulama OS-level kilit iddia etmiyor.

## I08 — Kalıcı durum, hata kurtarma ve gözlemlenebilirlik

**Amaç:** Yeniden açıldığında gerçek durumla UI'nin tutarlı olmasını sağlamak.

**Uygulama:** Local repository, App Groups dosya/tercih senkronu, izin durumunun her açılışta kontrolü, state reconciliation, korumalı local logging, migration şeması. Gereksiz analitik / sunucu yok.

**Öğren:** repositories, migration/versioning, error modeling, privacy by design, local diagnostics.

**Test:** cihaz restart, uygulama reinstall (persist garantisi varsayma), saat dilimi, yaz saati, izin iptali, app upgrade, bozuk kayıt; senaryo bazlı hata envanteri.

**GitHub:** `fix/ios-recovery`, `docs/ios-recovery-matrix`, PR.

**Kabul:** Tutarsız oturumlarda sistem ne yaptığını açık gösterir ve erişimi yanlışlıkla kapalı bırakmaz.

## I09 — Geçmiş, istatistik ve veri kontrolü

**Amaç:** Öz denetimi destekleyen ama yanıltıcı olmayan göstergeler sunmak.

**Uygulama:** tamamlanan / erken biten / doğrulanamayan oturumlar; başarı serisi; yerel kayıt temizleme / sıfırlama; şeffaf veri kullanım ekranı; sağlık iddiası olmayan metinler.

**Öğren:** local aggregation, query models, predictable state, privacy notice, basic analytics without tracking.

**Test:** 7 günlük seri, acil durum, izin kaybı, çift event, silinen verilerin geri görünmemesi; ekran/VoiceOver smoke.

**GitHub:** `feat/ios-history`, history test fixture ve PR.

**Kabul:** İstatistikler manuel test verileriyle birebir uyumlu, 'uyudu' gibi ölçülmeyen sonuçlar yok.

## I10 — Otomatik test, CI/CD ve performans

**Amaç:** Başka oturumda bile proje sağlığını ölçebilecek otomasyon kurmak.

**Uygulama:** Swift Testing/XCTest unit + UI, test plan; mock ScreenTime adapter; `xcodebuild` komutlarının dökümü; GitHub Actions `macos` runner uygulanabilirliği ve maliyetini kontrol et; test artifact, formatter/linter seçimi, Instruments kontrolü, crash and privacy review.

**Öğren:** deterministic tests, UI automation limits, CI runner/certificates, build logs, code review and branch rulesets.

**Test:** `I03` zaman motoru testleri, izin red, erken çıkış, state recovery, localization, VoiceOver, battery / memory smoke, cihaz matrisi.

**GitHub:** `ci/ios-checks`, Actions ve badge, required check (uygunsa), protected main, test report PR.

**Kabul:** Testler belgeli komutla çalışır, critical flows gerçek iPhone'da tekrar test edilmiştir.

## I11 — TestFlight beta ve mağaza hazırlığı

**Amaç:** Geliştirici dışı kullanıcıların kurup anlayabileceği beta.

**Uygulama:** App ID / signing / provisioning, Family Controls distribution entitlement ve extensions, App Store Connect ürün kaydı, privacy policy URL, App Privacy formu, açıklamalar / screenshots, internal TestFlight, harici beta gerekiyorsa review; izin video / troubleshooting.

**Öğren:** archive/export, build number/version, App Store Connect, crash feedback, privacy disclosures.

**Test:** temiz cihaz onboarding, izin, program, kapanma, acil erişim, revocation, restore, ekran boyutları, dark/light, hata raporu; beta checklist ve bug triage.

**GitHub:** Milestone `M3 Beta`, `v0.9.0-beta` tag (gerçek build sonrası), release note taslağı.

**Kabul:** Beta kurulumu ve temel gece senaryosu gerçek kullanıcı tarafından açıklama gerektirmeden tamamlanmıştır.

## I12 — App Store gönderim / dağıtım

**Amaç:** Mağaza politikalarıyla uyumlu ve doğru açıklamalı sürüm.

**Uygulama:** entitlement etkin, tüm target'lar doğru imzalı; gerçek fonksiyonları aşmayan ürün metni; yaş aralığı, veri toplama beyanı, support/privacy URL, reviewer notes (Screen Time nasıl açılır), ekran kayıtları, mağaza başvurusu; olası review reddinde düzeltme döngüsü.

**Öğren:** semver, release train, store review, phased release, incident management.

**Test:** release config smoke, app update, izin durumu migration, kısıtlamaların kaldırılması, store metadata eşleşmesi.

**GitHub:** `release/ios-1.0.0`, `v1.0.0-ios` tag / Release, changelog, issue/milestone kapanışı **yalnız gerçek yayın gerçekleşince**.

**Kabul:** App Store onayı ve mağaza URL'si kaydedildiğinde tamamlandı; yalnızca 'submitted' ise bekliyor.

## I13 — Yayın sonrası bakım

**Amaç:** Kullanıcı geri bildirimini öğrenme ve ürün kalitesine dönüştürmek.

**Uygulama:** crash triage, store yorumları, permission destek rehberi, kritik hotfix akışı, OS güncellemesi regresyon testi, GitHub backlog.

**Öğren:** semantic versions, root cause, regression prevention, observability without sensitive data.

**GitHub:** `bug` issue şablonu, hotfix branch, Patch Release, changelog, retrospective.

**Kabul:** Tekrarlanabilir yayın sonrası destek ve güvenli geri alma yöntemi belgeli.

## 4. iOS kabul ve test matrisi

| Test ID | Senaryo | Beklenti |
|---|---|---|
| IOS-T01 | İzin verilmedi / geri alındı | Kısıtlı değilse 'aktif' denmez; yeniden izin UI'si |
| IOS-T02 | 00:00–08:00 gün değiştirme | Önceden belirlenen yerel geceye ait doğru sonuç |
| IOS-T03 | Bir uygulama seçme ve engelleme | Gerçek cihazda shield görünür; kaldırılabilir |
| IOS-T04 | Geniş kategori + istisna | İstisnaların sınırları test kaydında |
| IOS-T05 | Uygulama arka planda / force quit | Davranış ölçülür ve doğru belgelenir |
| IOS-T06 | DeviceActivity bitiş | Ulaşılabilir cihazda kısıtlamalar geri kalkar |
| IOS-T07 | Yeni uygulama / web alan adı | Politikaya göre sınırları belgeli |
| IOS-T08 | Reboot / timezone / DST | Kayıtlı plan ve UI reconcile olur |
| IOS-T09 | Erken çıkış ve taahhüt | Bekleme, onay, sonuç kaydı doğru |
| IOS-T10 | Acil erişim / alarm | Temel sistem işlevleri etkilenmez |
| IOS-T11 | Large Text / VoiceOver | Formlar ve butonlar erişilebilir |
| IOS-T12 | TestFlight update | Data migration ve kritik akışlar geçer |

Her test `device model / iOS version / build / steps / expected / actual / pass|fail / evidence` ile kaydedilir. Hedef cihazlar henüz doğrulanmadı.

## 5. iOS risk kayıtları

| Kod | Risk | Plan B / karar kapısı |
|---|---|---|
| IR-01 | Family Controls distribution entitlement verilmemesi | Talebi erken başlat, release engeli olarak kaydet; scope revizyonu |
| IR-02 | Katı mod temel uygulama istisnalarını sağlayamaması | Yalnız kanıtlanan kapsamı tanıt; geniş kısıtlama vaadini çıkar |
| IR-03 | DeviceActivity kesin anda çalışmaması | Saat garantisini daralt, cihaz kullanımında reconcile et |
| IR-04 | Shield içinde özelleştirilmiş 60 saniyelik çıkış UI'si yapılamaması | Çıkışı uygulama içinden yönet; shield basit kalsın |
| IR-05 | Test cihazı / Apple account yok | UI/domain geliştirilebilir; enforcement kabulü bloklu kalır |
| IR-06 | Gizlilik/yanıltıcı store metni | App Review notlarını ve privacy dokümanını gözden geçir |

## 6. Her fazın GitHub kapanış standardı

- [ ] İlgili issue açık ve acceptance criteria ekli.
- [ ] Kısa ömürlü branch üzerinde değişiklik.
- [ ] Kodun en azından bir kritik yöntemi geliştirici kendi sözleriyle açıklayabiliyor.
- [ ] Test komutu, sonucu, cihaz sürümü / ekran kaydı PR'de.
- [ ] Bug ve kısıtlar kayıtlı; alternatifler ADR'ye işlendi.
- [ ] PR review kontrol listesi ve merge yapıldı.
- [ ] `PROJECT_STATE.md`, `SESSION_LOG.md`, `LEARNING_LOG.md` güncel.
- [ ] Sonraki faz/issue 'Ready' olarak işaretlendi.

**İlk iOS görevi:** `IOS-001 — Xcode proje oluşturma ve ilk build`; fakat önce ayrı iOS reposu kurulacak, mevcut Codex tasarımı incelenecek; engelleme prototipi kapsamı ayrı doğrulanacak.

## 7. Tarihli resmî kaynaklar

- https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement
- https://developer.apple.com/documentation/familycontrols/authorizationcenter
- https://developer.apple.com/documentation/familycontrols/familyactivitypicker
- https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule
- https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor
- https://developer.apple.com/documentation/deviceactivity/deviceactivitycenter
- https://developer.apple.com/documentation/managedsettings/shieldsettings/activitycategorypolicy
- https://developer.apple.com/documentation/managedsettingsui

*Son resmî kontrol: 26.11.2026. API ve App Store koşulları uygulama ve gönderim zamanında yeniden kontrol edilir.*
