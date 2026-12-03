NutriTrack - kurulum notları

1) Bu klasörün içeriğini GitHub'daki NutriTrack deposuna yükleyin. ZIP dosyasının kendisini değil, ZIP içindeki dosya ve klasörleri yükleyin.
2) Netlify'da aynı GitHub deposunu bağlayarak yayınlayın.
3) Uygulama temel öğün, su, kilo ve günlük kayıt takibini tarayıcıdaki localStorage alanında tutar.
4) Fotoğraf analizi bu pakette etkin değildir. Netlify Function yalnızca güvenli sunucu tarafı entegrasyon noktasıdır; API anahtarı ve gerçek bir görsel model entegrasyonu kurulmadan çalışmaz. API kullanımı ücret doğurabilir.
5) Veriler Safari'nin yerel saklama alanındadır; site verileri temizlenirse kaybolabilir. Düzenli yedek alın.
6) Hatırlatıcılar/arka plan push bildirimleri bu pakette etkin değildir. iOS PWA arka plan zamanlayıcısına güvenmeyin.
