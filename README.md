import random
import time

# Büyük Arkana (Major Arcana) Tarot Destesi - Sözlük (Dictionary) Yapısı
TAROT_DESTESI = {
    "0 - Deli (The Fool)": {
        "duz": "Yeni başlangıçlar, cesaret ve bilinmeyene atılan özgür bir adım. Niyetin için risk almaktan korkma, evren seni destekliyor.",
        "ters": "Düşüncesizce alınan kararlar, hazırlıksızlık veya gereksiz tereddüt. Adım atmadan önce planını gözden geçirmelisin."
    },
    "I - Büyücü (The Magician)": {
        "duz": "İhtiyacın olan tüm yetenek ve kaynaklar şu an elinde. Niyetini gerçeğe dönüştürmek için harekete geçme zamanı.",
        "ters": "Potansiyelini tam kullanamama, odak kaybı veya çevrendeki birinin yanıltıcı tavırları. Dikkatli olmalısın."
    },
    "II - Azize (The High Priestess)": {
        "duz": "Sezgilerine güven. Cevap dışarıda değil, kendi iç sesinde gizli. Biraz sabredip olayların perde arkasını görmeyi bekle.",
        "ters": "İç sesini görmezden geliyorsun. Gizli kalan sırlar veya bastırılmış duygular kararlarını bulanıklaştırabilir."
    },
    "III - İmparatoriçe (The Empress)": {
        "duz": "Bolluk, bereket, yaratıcılık ve şefkat. Niyetlendiğin konu güzel bir şekilde büyüyüp meyve verecek.",
        "ters": "Kendini ihmal etme, tıkanıklık veya aşırı duygusallık. Önce kendi enerjini toparlaman gerekiyor."
    },
    "IV - İmparator (The Emperor)": {
        "duz": "Disiplin, düzen ve sağlam temeller. Kontrolü eline aldığın ve mantıklı davrandığın sürece başarı seninle.",
        "ters": "Aşırı katılık, inatçılık veya kontrol kaybı. Esnek olmayı öğrenmen gereken bir süreçtesin."
    },
    "V - Aziz (The Hierophant)": {
        "duz": "Geleneksel yollar, bilgelik ve doğru rehberlik. Tecrübeli birinden alacağın tavsiye yolunu aydınlatabilir.",
        "ters": "Kalıpların dışına çıkma ihtiyacı. Başkalarının kurallarıyla değil, kendi doğrularınla hareket etmelisin."
    },
    "VI - Aşıklar (The Lovers)": {
        "duz": "Uyum, güçlü bağlar ve kalpten gelen önemli bir seçim. İlişkilerde ve kararlarda samimiyet kazanacak.",
        "ters": "Kararsızlık, uyumsuzluk veya yanlış bir tercih korkusu. Kalbin ile mantığın arasındaki dengeyi bulmalısın."
    },
    "VII - Savaş Arabası (The Chariot)": {
        "duz": "Kararlılık, irade ve zafer! Engelleri aşarak hedefine hızla ilerliyorsun, odaklanmayı bırakma.",
        "ters": "Yön kaybı, acelecilik veya kontrolsüz enerji. Biraz yavaşlayıp rotanı yeniden belirlemelisin."
    },
    "VIII - Güç (Strength)": {
        "duz": "İçsel güç, sabır ve şefkatle gelen hakimiyet. Zorlukları kaba kuvvetle değil, sakinliğinle aşacaksın.",
        "ters": "Özgüven eksikliği, sabırsızlık veya korkulara yenik düşme. Kendi gücünü hafife alma."
    },
    "IX - Ermiş (The Hermit)": {
        "duz": "İçe dönüş, derin düşünme ve kendi yolunu bulma. Kalabalıktan uzaklaşıp cevabı kendi içinde arayacağın bir dönem.",
        "ters": "Yalnızlık hissi, içine kapanma veya gerçeklerden kaçış. Yardım istemekten çekinmemelisin."
    },
    "X - Kader Çarkı (Wheel of Fortune)": {
        "duz": "Şans senden yana dönüyor! Beklenmedik güzel gelişmeler ve kaderin senin lehine işlediği bir döngü başlıyor.",
        "ters": "Geçici aksilikler ve kontrolün dışındaki değişimler. Direnmek yerine akışa uyum sağlamalısın."
    },
    "XI - Adalet (Justice)": {
        "duz": "Denge, dürüstlük ve hak yerini buluyor. Ektiğini biçeceğin, adil sonuçlar alacağın bir dönem.",
        "ters": "Haksızlık hissi, taraflı bakış açısı veya ertelenen bir yüzleşme. Objektif olmaya çalış."
    },
    "XII - Asılan Adam (The Hanged Man)": {
        "duz": "Olaylara bambaşka bir açıdan bakma zamanı. Kısa bir bekleyiş ve teslimiyet sana yeni bir farkındalık kazandıracak.",
        "ters": "Gereksiz direnç, zaman kaybı veya ilerleyememe hissi. Artık işe yaramayan şeyleri bırakmalısın."
    },
    "XIII - Ölüm (Death)": {
        "duz": "Büyük bir dönüşüm! Eski bir dönem tamamen kapanıyor ve senin için yepyeni, taze bir sayfa açılıyor.",
        "ters": "Değişime direnme ve geçmişe tutunma. Eski alışkanlıkları bırakmadıkça yenilik gelemez."
    },
    "XIV - Denge (Temperance)": {
        "duz": "Huzur, uyum ve orta yolu bulma. Sabırlı ve ölçülü ilerlediğinde her şey kendiliğinden yoluna girecek.",
        "ters": "Aşırılıklar, dengesizlik ve sabırsızlık. Hayatındaki tempoyu biraz dengelemen gerekiyor."
    },
    "XV - Şeytan (The Devil)": {
        "duz": "Seni kısıtlayan alışkanlıklara, takıntılara veya bağımlılıklara dikkat et. Zincirlerin anahtarı aslında senin elinde.",
        "ters": "Özgürleşme ve zincirleri kırma zamanı! Seni aşağı çeken durumlardan nihayet kurtuluyorsun."
    },
    "XVI - Yıkılan Kule (The Tower)": {
        "duz": "Ani ve sarsıcı bir aydınlanma. Sağlam olmayan temeller yıkılıyor ki yerine çok daha gerçeği kurulsun.",
        "ters": "Kaçınılmaz bir değişimi ertelemeye çalışmak. Korkularınla yüzleşirsen süreci daha hafif atlatırsın."
    },
    "XVII - Yıldız (The Star)": {
        "duz": "Umut, şifa ve ilham! Zor zamanların ardından gelen ferahlık ve dileklerinin gerçekleşme enerjisi.",
        "ters": "Umutsuzluk, inanç kaybı veya hayal kırıklığı. Işığın sönmedi, sadece bulutların dağılmasını bekle."
    },
    "XVIII - Ay (The Moon)": {
        "duz": "Belirsizlikler, derin rüyalar ve sezgisel mesajlar. Her şey göründüğü gibi olmayabilir, sislerin dağılmasını bekle.",
        "ters": "Korkuların azalması ve gizli gerçeklerin ortaya çıkması. Kafa karışıklığı yerini netliğe bırakıyor."
    },
    "XIX - Güneş (The Sun)": {
        "duz": "Mutluluk, başarı, netlik ve yüksek enerji! Niyetinle ilgili en aydınlık ve pozitif sonuçlara ulaşıyorsun.",
        "ters": "Geçici bir karamsarlık veya başarının biraz gecikmesi. Pozitif bakış açını korumalısın."
    },
    "XX - Mahkeme (Judgement)": {
        "duz": "Uyanış, yenilenme ve önemli bir karar anı. Geçmişten ders çıkarıp hayatında yeni bir seviyeye geçiyorsun.",
        "ters": "Kendini aşırı eleştirme, pişmanlık veya çağrıyı duymazdan gelme. Geçmişi affedip önüne bakmalısın."
    },
    "XXI - Dünya (The World)": {
        "duz": "Tamamlanma, bütünlük ve büyük bir döngünün başarıyla sonuçlanması. Emeklerinin karşılığını alıyorsun!",
        "ters": "Yarım kalan işler, kapanmamış hesaplar. Son adımı atıp süreci tamamlaman gerekiyor."
    }
}

def kart_cekimi_yap():
    print("\n" + "=" * 55)
    print("       ✨ GÜNLÜK TAROT FALI VE NİYET OKUMASI ✨")
    print("=" * 55)
    
    niyet = input("\nNiyetini veya cevabını aradığın soruyu yaz (ya da Enter'a bas): ").strip()
    if not niyet:
        niyet = "İçimden tuttuğum özel niyet"

    print("\nKartlar karıştırılıyor ve senin için 5 kart masaya açılıyor...")
    time.sleep(1)

    # Desteden rastgele 5 benzersiz kart seçiyoruz
    tum_kart_isimleri = list(TAROT_DESTESI.keys())
    masadaki_kartlar = random.sample(tum_kart_isimleri, 5)

    print("\n--- MASADAKİ KAPALI KARTLAR ---")
    for i in range(1, 6):
        print(f"  [{i}] 🎴 Kapalı Tarot Kartı #{i}")
    print("-" * 32)

    # Kullanıcının 1-5 arası geçerli bir seçim yapmasını sağlama
    while True:
        secim = input("\nSeni kendine çeken kartın numarasını seç (1-5): ").strip()
        if secim in ["1", "2", "3", "4", "5"]:
            secilen_indeks = int(secim) - 1
            break
        else:
            print("⚠️ Lütfen sadece 1 ile 5 arasında bir rakam gir.")

    secilen_kart = masadaki_kartlar[secilen_indeks]
    # Kartın düz mü ters mi geleceğini rastgele belirliyoruz
    yon = random.choice(["duz", "ters"])
    yon_metni = "DÜZ" if yon == "duz" else "TERS"
    yorum = TAROT_DESTESI[secilen_kart][yon]

    print("\n" + "*" * 55)
    print(f"🔮 Niyetin: {niyet}")
    print(f"🃏 Seçtiğin Kart ({secim}. Kart): {secilen_kart} [{yon_metni}]")
    print("-" * 55)
    print(f"📜 Kartın Mesajı:\n{yorum}")
    print("*" * 55)

def ana_program():
    while True:
        kart_cekimi_yap()
        tekrar = input("\nBaşka bir niyet için tekrar kart çekmek ister misin? (e/h): ").strip().lower()
        if tekrar != "e":
            print("\nEvrenin mesajları seninle olsun. Görüşmek üzere! ✨")
            break

if __name__ == "__main__":
    ana_program()
