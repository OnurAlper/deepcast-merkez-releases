# DeepCast Merkez 1.1.0

Windows x64 için tek dosyalı yönetim paneli. Ana bilgisayarda DeepCastMerkez.exe dosyasını yazılabilir bir klasöre indirip çalıştırın. Uygulama açılışta yeni sürümleri denetler ve imzası doğrulanan güncellemeyi bir sonraki açılış için kurar.

- Yerel VMware Workstation makinelerini ve VmCloneManager hedef klasörünü listeler.
- Bağlı makinelerin işlemci yükünü, RAM tüketimini ve sabit disklerinin kullanılan ve toplam alanını gösterir.
- Sanala çift tıklayarak bağlanın. Tam masaüstü modunda fare ve klavyeyi kullanabilirsiniz. Metin2 görünümü izleme içindir.
- Bot ayarlarını tek makineye, seçili gruba veya bağlı makinelerin tamamına uygulayın.

## İlk bağlantı

Her sanalda Merkez ile uyumlu, eşleştirmeyi destekleyen FishBot sürümü gerekir. Eski HTTP ajanları desteklenmez. FishBot bu pakete dahil değildir.

1. Ana bilgisayarda **Eşleştir** düğmesiyle her sanal için ayrı bir dosya oluşturun.
2. Dosyayı güvenli biçimde ilgili sanala taşıyın. Sanaldaki FishBot kullanıcısının **%LOCALAPPDATA%\DeepCastMerkez\FishBot.pair** yoluna kaydedin. Klasör yoksa oluşturun. Dosyayı paylaşmayın ve klonlara kopyalamayın.
3. Sanalda FishBot'u yeniden başlatın. Ana bilgisayarda **Tara** düğmesine basın. Otomatik keşif çalışmazsa **IP Ekle** ile özel ağ adresini ve FishBot günlüğünde yazan portu girin.
4. Erişimi iptal etmek için sanalda eşleştirme dosyasını silip FishBot'u yeniden başlatın.

Aynı güvenilir özel ağda kullanın. UDP 47312 keşif, TCP 47313–47323 bağlantı içindir. Bu portları internete açmayın. FishBot kapalıyken masaüstü akışı ve konuk ölçümleri durur. Yerel VMware konsolu ve güç işlemleri VMware kurulumuna bağlıdır.
