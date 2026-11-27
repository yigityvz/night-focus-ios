# NIGHT FOCUS | Ortak Proje Yönetimi ve Öğrenme Sözleşmesi

**Sürüm:** 1.1 • **Tarih:** 27.11.2026 • **Durum:** Plan / henüz kod yok  
**Ürün adı:** Night Focus (geçici çalışma adı)  
**Platformlar:** Native iOS (Swift + SwiftUI), native Android (Kotlin + Jetpack Compose)

## 1. Yönetici özeti

Night Focus, kullanıcının kendi belirlediği gece saatlerinde dikkat dağıtan uygulama kullanımını sınırlayan, uykuya hazırlık sürecini destekleyen, kontrolü ve acil erişimi kullanıcıda bırakan bir dijital iyi oluş ürünüdür. İki kullanım deneyimi vardır: **Katı Mod**, sistemin izin verdiği ölçüde izinli temel işlevler dışındaki uygulamaları kısıtlamayı hedefler; **Esnek Mod**, kullanıcının seçtiği uygulamaları kısıtlamayı hedefler. Katı Mod'dan normal, isteğe bağlı erken çıkışta 60 saniyelik düşünme / onay akışı ve o gecenin başarı serisini sona erdiren öz taahhüt yaklaşımı önerilir; teknik uygulanabilirliği henüz kanıtlanmamıştır. Acil durumlar ve cihaz sahibinin sistem kontrolü engellenmez.

**Stratejik hedef:** İki mağazada yayınlanabilecek, gizlilik odaklı bir uygulama çıkarmak ve geliştiricinin mobil sektöründe ihtiyaç duyduğu temel/pratik yetkinlikleri her fazda uygulayarak öğrenmesini sağlamak.

## 2. Değiştirilmeyecek çalışma kuralları

1. **Kod yazımı:** Codex kullanılmayacak. Mobil kodlar kullanıcıyla ChatGPT arasında, küçük parçalara bölünerek yazılacak. Codex yalnızca tasarım araştırması / düzenlenebilir UI/UX çıktısı için opsiyonel. Tasarım araçları kodu projeye kendiliğinden eklemeyecek.
2. **Öğreticilik:** Konu ilk kez geçtiğinde 5 adım: (a) sade açıklama, (b) neden ve alternatifler, (c) proje içindeki yeri, (d) küçük örnek / birlikte uygulama, (e) test + geri anlatma. Temel bilgiler hatırlanıyor varsayılmayacak.
3. **Tek iş prensibi:** Aynı oturumda tek odaklı issue; önce küçük doğrulanabilir değişiklik, sonra test, sonra commit/PR. Gerekmediği sürece yüzlerce satırlık hazır kod veya uzun Copilot/Codex prompt'u yok.
4. **Native:** iOS Swift + SwiftUI; Android Kotlin + Compose. Paylaşılan tasarım dili olacak, ancak ekranların iOS HIG ve Material 3 gerekliliklerine doğal uyumu korunacak. Ortak kaynak kod zorunluluğu yok.
5. **İsimlendirme:** Dosyalar, klasörler, değişkenler, API adları, README ve kodda görünen kullanıcı metinleri İngilizce; öğretici sohbet ve plan açıklamaları Türkçe olabilir. Kullanıcıya görünen metinler yerelleştirilebilir kaynaklarda tutulacak; ilk tasarımda Türkçe/İngilizce metin karşılıkları hazırlanacak.
6. **Gizlilik:** Hesapsız, çevrimdışı, local-first MVP. Gereksiz kullanıcı verisi, geniş paket görünürlüğü, rehber / bildirim okuma veya partner gözetimi yok. 4 GB VDS yalnızca ileride açık bir özellik ihtiyacı doğarsa gündeme gelecek.
7. **Güvenlik:** Phone / emergency / alarm / accessibility işlevlerine zarar verecek 'aşılamaz kilit' vaadi yok; cihaz sahibi izinleri iptal edebilir ve uygulamayı kaldırabilir. Normal çıkışı zorlaştırmak, acil erişimi engellemek demek değildir.
8. **Kanıt odaklı durum:** 'Bitti' demek için çalışan kod + test çıktısı + GitHub PR/commit referansı + güncel durum dosyası gerekir. Yapılmayan bir iş 'tamamlandı' yazılmaz.
9. **Faz kapanışı:** Her fazda issue, branch, commit, PR, manuel/otomatik test kanıtı, öğretici özet, `PROJECT_STATE.md` ve `SESSION_LOG.md` güncellemesi yapılır. GitHub becerileri aşamalı genişler.
10. **Öncelik:** Kurallara uygun güvenilir engelleme prototipi > UI parlaklığı > yan özellikler. UI/UX tasarım dili başta belirlenir, ama prototipten önce değişmez teknik vaat haline getirilmez.

## 3. Ürün kapsamı ve etik davranış

| Kapsam | MVP | Sonra / opsiyonel |
|---|---|---|
| İki mod | Katı ve Esnek mod; izinlere bağlı gerçek engelleme | Kişiye özel farklı profiller |
| Planlama | 00:00–08:00 gibi gece yarısını aşan periyot, tekrar günleri | Tatil / istisna takvimi |
| Kullanıcıya açıklama | İzin durumları, riskler, desteklenmeyen özellikler | Kurulum sihirbazı varyantları |
| Taahhüt | Çıkış uyarısı, açıklama, 60 saniye hedefi; teknik spike'a bağlı | Sanal puan, partner desteği |
| Güvenlik | Acil erişim, çıkış / izin iptali bilgilendirmesi | Güvenilir kişi özelliği (opt-in) |
| İstatistik | Oturum başarı / erken çıkış / doğrulanamadı | Daha geniş cihaz kullanım metrikleri |
| Erişim | Hesapsız yerel kullanım | İsteğe bağlı senkronizasyon |

**Başarı metriği:** Sorunsuz yürüyen program, cihaz sahibi açısından anlaşılır izinler, gerçek cihazda tutarlı engelleme, engelleme süresi sonunda erişim restorasyonu, düşük crash oranı, beta geri bildirimi. '8 saat uyudu' veya 'bağımlılığı tedavi etti' gibi sağlık / davranış iddiaları yapılmaz.

**Başarı serisi kuralı:** Gönüllü erken durdurma, 'tamamlanan gece' serisini sona erdirebilir; geçmiş başarılı geceler silinmez. Acil erişim, izin arızası, uygulamanın sistem tarafından durdurulması ve hatalı ölçüm kullanıcı aleyhine otomatik ceza üretmez. 'Doğrulanamadı' ayrı durumdur.

## 4. Ortak akış ve ekran sözleşmesi

1. Welcome / onboarding -> 2. Permission explanation -> 3. Mode selection -> 4. App selection / allowlist -> 5. Schedule editor -> 6. Home / next session -> 7. Active session -> 8. Commitment / exit -> 9. History -> 10. Settings / support.

Ana ekran durumları: `NotConfigured`, `PermissionRequired`, `Scheduled`, `StartingSoon`, `Active`, `Paused`, `Completed`, `Interrupted`, `PermissionRevoked`, `Unsupported`. Bunlar UI etiketleri; teknik durum makinesi platforma göre uyarlanacak.

**Planlama sözleşmesi:** Yerel saat ve gün seçimi saklanır; gece yarısı aşımı doğru hesaplanır; aynı gün / bir sonraki gün sınırı test edilir; DST, timezone, cihaz saati değişimi ve yeniden başlatma olaylarında beklenen sonuç açıkça belgelenir. İşletim sistemi geri çağrıları saniye kesinliğinde garanti değildir.

## 5. Ortak UI/UX karar taslağı (tasarım brifiyle birlikte kullan)

**Görsel yön:** Calm dark-first, az dikkat dağıtıcı, yumuşak lacivert taban ve soğuk mavi / lavanta vurgular; yoğun oyunlaştırma ve suçlayıcı mesajlar yok. Light mode desteği tasarlanacak. Semantik renkler: `background #0B1220`, `surface #162235`, `primary #A8B8FF`, `onBackground #F1F5FF`, `muted #BBC8DB`, `success #85D4B4`, `warning #F1C47B`, `danger #F3A7A7`; erişilebilir kontrast doğrulanmadan son renk olarak sabitlenmez.

**Navigasyon:** 3 ana bölüm: Home, History, Settings; 'Create/Edit Routine' ve 'Mode' akışları ayrı form ekranları. iOS tab bar ve native picker; Android NavigationBar ve Material time picker. Platformların sistem ekranlarını (Screen Time shield / izin ayarları) kendi arayüzümüz gibi gösterme veya kopyalama yok.

**Codex tasarım durumu (27.11):** Kullanıcı tasarımın oluşturulduğunu bildirdi; dosyalar henüz incelemeye sunulmadı. **Beklenen inceleme çıktıları:** 10 ekran + durum varyantları, token listesi, erişilebilir durumlar, TR/EN copy, Figma'da düzenlenebilir component ve Auto Layout, prototip akışları. Tam ayrıntı: `docs/03_UIUX_CODEX_BRIEF.md`.

## 6. Karar kapıları (go / no-go)

- **G0 — Ürün ve tasarım yönü:** İş kuralları, güvenlik, ekran akışı ve tasarım brifi hazır; tasarım *taslak*, test edilmemiş davranışlar koşullu gösterilir.
- **G1 — iOS fizibilitesi:** Gerçek iPhone'da Family Controls yetkisi, app picker, seçili uygulama shield, start/end, kategori/allowlist deneyi; belge + ekran kayıtları. Distribution entitlement başvuru yolu doğrulanır.
- **G2 — Android fizibilitesi ve politika:** Usage access + paket görünürlüğü, tercih edilen engelleme POC ve ilgili Google Play politikaları değerlendirilir. Accessibility kullanımına otomatik izin verilmiş varsayılmaz. Reddedilirse alternatif ürün kapsamı yazılı karar olur.
- **G3 — Tasarım onayı:** İki platform ekranları, boş/hata/izin reddi, acil durum akışları, erişilebilirlik ve yerelleştirme; yeni UI/UX işine başlamadan prototip bulgularına göre güncelleme.
- **G4 — MVP kararlılık:** Her platform için kritik otomatik ve fiziksel cihaz testleri geçer; kritik bug yok; güvenlik kontrolleri tamam.
- **G5 — Dağıtım:** Store politikaları, gizlilik formları, beta test ve kullanıcı geri bildirimi; gerçek onay gerçekleşmeden 'yayınlandı' yazılmaz.

## 7. GitHub projesi — öğretim basamakları

**Repo kararı (27.11.2026):** İki ayrı private repo: `night-focus-ios` ve `night-focus-android`. Her repo kendi `/docs`, `/.github`, tasarım kayıtları, kod, test, CI/CD ve release tarihçesini taşır. Ortak ürün kararları `docs/PRODUCT_CONTRACT.md` dosyasında iki repoda eşit tutulur; değişiklikler çapraz issue ile izlenir.

**Issue sistemi:** `type:feature`, `type:bug`, `type:spike`, `type:docs`, `type:test`; `platform:ios`, `platform:android`, `platform:shared`; `priority:p0..p2`; `status:blocked` etiketleri. Proje panosu: Backlog, Ready, In Progress, Review, Testing, Done. Milestones: M0 Foundation, M1 Feasibility, M2 MVP, M3 Beta, M4 Release.

**GitHub öğrenme merdiveni:**
1. Başlangıç: repo, README, .gitignore, clone, status, add, commit, push, history, Issues, Projects.
2. İlk özellikler: topic branch, draft PR, PR açıklaması, diff, inline comment, squash merge, linked issue, milestone.
3. İlk testler: Android `ubuntu-latest` CI; iOS için Mac runner gereksinimi/maliyetini doğrulayıp koşullu CI; test raporu ve required checks mümkünse eklenir.
4. Olgunlaştırma: branch rulesets, CODEOWNERS (gerekliyse), Dependabot, dependency review / secret scanning özelliklerinin plan ve repo görünürlüğüne bağlı kullanımı, semver/tag, GitHub Releases.
5. Yayın: TestFlight ve Play beta için sürüm kayıtları, release notes, bug triage; feedback issue'ları. Her özellik **o aşamada anlamlıysa** kullanılır; GitHub'daki tüm ürünleri göstermelik kullanmak hedef değildir.

**Her PR kontrol listesi:** Neyi/neden değiştirdik? Alternatif? Önce/sonra? Test komutu ve sonuç? Ekran görüntüsü? Gizlilik/erişilebilirlik etkisi? Bağlı issue? `PROJECT_STATE` ve `SESSION_LOG` güncel mi?

## 8. Çalışma oturumu protokolü (asistanın öğretici sorumluluğu)

**Başlangıç:** `PROJECT_STATE.md` oku → son PR/commit/issue doğrula → yalnızca sıradaki küçük işi seç → mevcut bilgiye göre kavramı açıkla → dosya/komut adımlarını ver. Önceki sohbet hafızası duruma kanıt değildir. 

**Uygulama:** İşlem yapılacak işletim sistemini ayır (macOS Terminal, Windows PowerShell), nereye yazılacağını söyle, komutların çıktılarını kontrol et, gerekli olduğunda kısa alıştırma sorusu sor. Büyük kod bloklarını açıklamasız bırakma. Başarısız komutta çözümü log'a dayandır; aynı yanlışı tekrarlatma.

**Kapanış:** Neyi öğrendik? Hangi dosyalar değişti? Test durumu? Commit hash/PR? `PROJECT_STATE.md` güncelle → `SESSION_LOG.md` ekle → sonraki issue'yu tek cümleyle belirt. Kullanıcı yeni sohbet açtığında sadece güncel repo dosyalarıyla devam edebilsin.

**Yeni sohbet açılışı:** `docs/NEW_CHAT_HANDOFF.md` içindeki metin kopyalanır, repo URL'si veya en azından `PROJECT_STATE.md`, ilgili roadmap ve son `SESSION_LOG.md` paylaşılır. GitHub erişimi yoksa dosyalar yüklenir. Kaynak kodu / dosya erişimi olmadan yapılmış ilerleme tahmin edilmez.

## 9. Kalite ve test stratejisi (platformdan bağımsız)

**Birim:** schedule normalization, gece yarısı, tekrar günleri, durum makinesi, istisnalar, seri puanlama. **Integration:** izinler, kalıcılık, scheduler ve enforcement adapter. **UI:** onboarding, hata, izin reddi, mod seçimi, erişilebilirlik. **E2E/manuel:** gerçek cihazda engelleme ve geri açılma, kapalı ekran, yeniden başlatma, force stop, zaman dilimi, pil kısıtlamaları, kaldırma/izin iptali, acil kullanım. Başarı kanıtı test sonuçları ve cihaz/OS sürümüyle kayda alınır.

**Release bloğu:** Acil çağrı veya alarmlarda bozulma, kalıcı kilitleme, izin dışı veri toplama, uygulama/izin kaldırıldıktan sonra yanlış engelleme, kendiliğinden başlamayan/bitmeyen kritik oturum, kullanıcıdan habersiz izleme, yoğun pil tüketimi, yüksek çökme — bu bulguların herhangi biri varsa yayın durur.

## 10. İlk yapılacaklar / gerçek durum

- [x] Ürün fikri ve iki mod tartışıldı (sohbet kararı).
- [x] İlk teknik riskler ve proje raporları konuşuldu.
- [x] Bu yönetim / plan dokümanlarının taslakları hazırlandı (26.11.2026).
- [ ] Repo gerçekten GitHub'da açıldı; URL kaydedildi.
- [ ] Yerel repo clone edilip ilk commit/push yapıldı.
- [ ] UI/UX tasarım çalışması Codex/Figma ile üretildi ve incelendi.
- [ ] Fiziksel iPhone ve Android test cihazları teyit edildi.
- [ ] iOS ve Android teknik POC çalıştırıldı.

**Aktif aşama:** G0 / proje kurulumu ve UI/UX tasarım yönü. **Bir sonraki tek somut görev:** iki ayrı repoyu (`night-focus-ios`, `night-focus-android`) açmak ve bu plan dosyalarını ilk commit ile yüklemek. UI/UX brifi aynı fazda hazırlanmış durumda; henüz tasarım onayı yok.

## 11. Doğrulama kaynakları (26.11.2026)

- Apple Family Controls entitlement: https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement
- Apple DeviceActivityMonitor: https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor
- Apple Shield Settings policies: https://developer.apple.com/documentation/managedsettings/shieldsettings/activitycategorypolicy
- Android UsageStatsManager: https://developer.android.com/reference/android/app/usage/UsageStatsManager
- Android alarms and background: https://developer.android.com/develop/background-work/services/alarms
- Play Accessibility policy: https://support.google.com/googleplay/android-developer/answer/18265346
- Play target SDK policy: https://support.google.com/googleplay/android-developer/answer/11926878
- Play new personal accounts testing: https://support.google.com/googleplay/android-developer/answer/14151465

*Not: Mağaza ve API politikaları değişebilir; yayın fazında tarihli olarak yeniden doğrulanacak.*


> **OVERRIDE (2026-11-27):** If any older paragraph suggests a monorepo or that designs have not been generated, the accepted decision is **two separate repositories**, and Codex designs are **reported generated but not yet reviewed or approved**. `PROJECT_STATE.md` is the factual status source.
