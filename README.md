# Otel Yönetim Sistemi

Oda, müşteri ve rezervasyon işlemlerini yöneten C++ konsol uygulaması. 2023 yılında nesne yönelimli tasarım üzerine geliştirdim.

## Kapsam

- **Yönetim:** Oda envanteri ve müşteri kayıtları ayrı bir yönetici ekranından yürütülür.
- **Rezervasyon:** Beş oda tipi, oda numarası ve müşteri bilgisiyle eşleştirilir.
- **Kalıcılık:** Kayıtlar, oda tipine göre ayrılmış veri dosyalarında saklanır.

## Tasarım

Müşteri, otel ve yönetici sınıfları bir kalıtım hiyerarşisi oluşturur. Veriler kapsülleme ile korunur; işlev ve operatör aşırı yükleme, `friend` işlevler ve nesne bileşimi birlikte kullanılır.

## Kurulum

```bash
g++ -std=c++17 main.cpp hotel.cpp -o otel
./otel
```

## Teknolojiler

`C++` `OOP` `STL` `fstream`
