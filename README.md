# Günlük Tarot Falı ve Niyet Okuma Uygulaması

Bu proje, **Programlamaya Giriş** dersi kapsamında Python dili kullanılarak geliştirilmiş konsol tabanlı bir interaktif tarot falı uygulamasıdır.

## Projenin Amacı ve Özellikleri
- Kullanıcıdan bir niyet veya soru girmesini ister.
- 22 kartlık Büyük Arkana (Major Arcana) tarot destesi içerisinden rastgele **5 kapalı kart** seçerek ekrana sunar.
- Kullanıcının 1 ile 5 arasında seçtiği kartı açar ve kartın **Düz** veya **Ters** gelme durumunu rastgele belirler.
- Seçilen kartın yönüne göre niyete özel yorumu ekrana yazdırır.
- Hatalı girişlere karşı kontrol mekanizması (`1-5` arası seçim doğrulaması) ve tekrar oynama döngüsü içerir.

## Nasıl Çalıştırılır?
Proje yalnızca Python'ın standart kütüphanelerini (`random`, `time`) kullanır; harici bir paket kurulumu gerektirmez.

1. Bilgisayarınızda Python 3 yüklü olduğundan emin olun.
2. Projeyi indirin veya klonlayın:
   ```bash
   git clone <REPO_LINKINIZ>
