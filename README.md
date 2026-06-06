# KOU BK — Prompt Yarışması Uygulaması

Kocaeli Üniversitesi Bilgisayar Kulübü (KOU BK) Bahar Şenlikleri kapsamında düzenlenen **Prompt Yarışması** için geliştirilmiş web tabanlı bir zamanlayıcı ve prompt gösterim uygulamasıdır.

Yarışmacıların ekranda beliren yaratıcı metinleri (prompt) baz alarak, belirlenen süre içerisinde en kaliteli görseli üretmek için yarışmasını kolaylaştırmak amacıyla tasarlanmıştır.

## 🚀 Özellikler

- **Gelişmiş Arayüz**: Siberpunk ve devre kartı motifleriyle süslenmiş, modern ve dinamik karanlık tema (dark mode) tasarımı.
- **Rastgele Sıralama**: Promptlar, Fisher-Yates karıştırma algoritması kullanılarak her oyunda tamamen rastgele sıralanır.
- **Dinamik Geri Sayım**: Her soru için dairesel SVG animasyonuna sahip 90 saniyelik geri sayım sayacı. Son 10 saniyede uyarı animasyonu devreye girer.
- **Aşamalı Akış**: Başlangıç ekranı, kurallar yönergesi, yarışma ekranı ve toplam istatistiği gösteren bitiş ekranı.
- **Kurulumsuz Çalışma**: Sunucu veya ek kütüphane gerektirmez. Doğrudan tarayıcıda çalışır.

## 📁 Dosya Yapısı

- `index.html`: Uygulamanın tasarımı, CSS stilleri ve ekran geçiş mantığını barındıran ana dosya.
- `prompts.js`: Yarışmada kullanılacak tüm promptların listelendiği Javascript veri dosyası.
- `promptörnek.txt`: Proje hazırlık aşamasında derlenmiş örnek promptların bulunduğu taslak dosyası.

## 🛠️ Nasıl Çalıştırılır?

Projeyi çalıştırmak için herhangi bir paket yöneticisi veya yerel sunucu kurulumuna gerek yoktur. 
Sadece **`index.html`** dosyasına çift tıklayarak uygulamanızı tarayıcıda hemen kullanmaya başlayabilirsiniz.
