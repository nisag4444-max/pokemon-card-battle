# Pokedex — Pokemon Go Card Game

React ve Vite kullanılarak geliştirilmiş bir Pokémon kart oyunu uygulamasıdır. 8 farklı Pokémon rastgele olarak iki oyuncuya 4'erli eller halinde dağıtılır; her elin toplam deneyim puanı (`EXP`) hesaplanır ve yüksek puana sahip el kazanan olarak gösterilir.

## Önizleme

![Uygulama Önizlemesi](./pokemon.gif)

## Özellikler

- **Rastgele El Dağıtımı:** `Pokegame` bileşeni her yenilemede 8 Pokémon'u iki oyuncuya rastgele dağıtır.
- **Kazanan / Kaybeden Belirleme:** Her iki elin toplam `base_experience` değeri hesaplanır ve `Winning Player` / `Losing Player` durumu gösterilir.
- **Pokémon Kartları:** `Pokecard` bileşeni PokeAPI üzerinden resmi Pokémon görsellerini yükler ve isim, tür (`Type`) ve deneyim (`EXP`) bilgilerini hover animasyonuyla sunar.

## Kullanılan Teknolojiler

- [React](https://react.dev/)
- [Vite](https://vite.dev/)


## Proje Yapısı

```text
src/
├── App.jsx          # Ana uygulama bileşeni ve başlık
├── App.css          # Uygulama geneli stiller
├── Pokegame.jsx     # Pokémon listesi, rastgele dağıtım ve skor hesaplama
├── Pokedex.jsx      # Oyuncu eli, toplam EXP ve kazanan/kaybeden görünümü
├── Pokedex.css      # Pokedex düzeni ve durum renkleri
├── Pokecard.jsx     # Tekil Pokémon kartı bileşeni
├── Pokecard.css     # Kart tasarımı ve hover animasyonu
├── index.css        # Genel sayfa ve yazı tipi stilleri
└── main.jsx         # Uygulama giriş noktası
```

## Kurulum ve Çalıştırma

Bağımlılıkları yükleyin:

```bash
npm install
```

Geliştirme sunucusunu başlatın:

```bash
npm run dev
```

Diğer komutlar:

- `npm run build` — Üretim derlemesini (`dist/`) oluşturur.
- `npm run preview` — Üretim derlemesini yerel olarak önizler.
- `npm run lint` — ESLint kontrollerini çalıştırır.
