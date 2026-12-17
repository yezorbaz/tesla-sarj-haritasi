# Tesla şarj haritası

Tesla tarayıcısında açılan, Türkiye'deki şarj ağlarını tek haritada gösteren sayfa.

- İstasyon verisi: OpenStreetMap (Overpass API), © OpenStreetMap katkıcıları, ODbL.
- Harita görüntüsü: OpenStreetMap karoları, sayfada koyu renge çevriliyor (OSM karo kullanım kurallarına uygun, kişisel kullanım).
- Fiyatlar: haberlerde yayımlanan listelerden alındı (Ekim ve Nisan 2026), sık değişir.
- Marka seçimi ve eklenen markalar tarayıcıda saklanır.
- İkinci kaynak: Open Charge Map (ücretsiz API anahtarı gerekir). Anahtar `config.js` dosyasına ya da sayfadaki "Kaynaklar" bölümüne girilir. İki kaynakta da olan istasyon bir kez gösterilir.

## Rota
- İstasyon kartındaki "Buraya rota çiz" düğmesi, bulunduğun yerden istasyona araç rotasını haritaya çizer. Rota FOSSGIS'in herkese açık OSRM sunucusundan (routing.openstreetmap.de) gelir; kuralı gereği saniyede en fazla bir istek gönderilir ve kaynak haritada gösterilir.
- "Google Haritalar" ve "Waze" düğmeleri aynı hedefe yol tarifini o uygulamalarda açar.
- Sayfa, hedefi aracın kendi navigasyonuna gönderemez.
