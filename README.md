# Otel Yönetim Sistemi

Oda, müşteri ve rezervasyon süreçlerini yöneten, nesne yönelimli mimariyle C++ ile geliştirilmiş otel yönetim sistemi.

## Özellikler

- **Yönetim:** Oda envanteri ve müşteri kayıtları ayrı bir yönetici ekranından yürütülür.
- **Rezervasyon:** Beş oda tipi, oda numarası ve müşteri bilgisiyle eşleştirilir.
- **Kalıcılık:** Kayıtlar, oda tipine göre ayrılmış veri dosyalarında saklanır.

## Mimari ve Tasarım

Müşteri, otel ve yönetici sınıfları bir kalıtım hiyerarşisi oluşturur. Veriler kapsülleme ile korunur; işlev ve operatör aşırı yükleme, `friend` işlevler ve nesne bileşimi birlikte kullanılır.

## Kurulum ve Çalıştırma

```bash
g++ -std=c++17 main.cpp hotel.cpp -o otel
./otel
```

## Teknoloji Yığını

`C++` `OOP` `STL` `fstream`
