# 📱 Pokédex

**Pokédex**, React Native ve TypeScript kullanılarak geliştirilmiş bir Pokémon keşif uygulamasıdır. Pokémon'ları türlerine göre renklendirilmiş kartlarla görüntüleyebilir, farklı Pokémon bölgelerini keşfedebilir ve kendi favori listeni oluşturabilirsin.

Uygulama; modern bir arayüz, kullanıcı kimlik doğrulama ekranları ve kişiselleştirilmiş favori sistemiyle kapsamlı bir Pokédex deneyimi sunmayı amaçlar.

## 🛠️ Teknolojiler

![React Native](https://img.shields.io/badge/React_Native-0.86-61DAFB?logo=react&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.x-764ABC?logo=redux&logoColor=white)
![React Navigation](https://img.shields.io/badge/React_Navigation-7.x-6B52AE)
![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-lightgrey)

---

## 📸 Ekran Görüntüleri

![Pokédex Demo](./pokdex.gif)

## ✨ Özellikler

- **Onboarding:** Uygulamayı ilk açan kullanıcılar için 3 adımlı tanıtım ekranları. İstenildiğinde atlanabilir.
- **Pokémon Listesi:** Pokémon'ları numara, isim, görsel ve tür bilgileriyle görüntüleme.
- **Tür Bazlı Tasarım:** Pokémon kartları türlerine özel renklerle tasarlanır ve SVG tür ikonlarıyla desteklenir.
- **Bölgeler:** Kanto, Johto, Hoenn, Sinnoh, Unova ve Kalos gibi Pokémon bölgelerini nesil bilgileri ve başlangıç Pokémon'larıyla keşfetme.
- **Kullanıcı Kimlik Doğrulama:** Kayıt olma, giriş yapma ve şifremi unuttum ekranları.
- **Favoriler:** Kullanıcıya özel favori Pokémon listesi oluşturma ve düzenleme.
- **Profil:** Kullanıcı bilgilerini görüntüleme ve oturumu kapatma.
- **Alt Navigasyon:** Pokémonlar, Bölgeler, Favoriler ve Hesabım sekmeleri arasında kolayca geçiş yapma.

## 🧰 Kullanılan Teknolojiler

| Alan | Teknoloji |
|---|---|
| Framework | React Native 0.86 |
| UI Library | React 19 |
| Programlama Dili | TypeScript 5.8 |
| State Yönetimi | Redux Toolkit + React Redux |
| Navigasyon | React Navigation 7 |
| İkonlar | iconsax-react-nativejs |
| SVG Desteği | react-native-svg |
| Test | Jest |
| Kod Kalitesi | ESLint + Prettier |

## 📂 Proje Yapısı

```text
pokedex/
├── App.tsx
├── index.js
├── android/
├── ios/
└── src/
    ├── assets/              # Pokémon görselleri ve sekme ikonları
    ├── components/
    │   ├── navigaton/       # Navigasyon ikonları
    │   ├── pokedex/         # Pokémon kartları
    │   ├── regions/         # Bölge kartları
    │   └── ui/              # Ortak arayüz bileşenleri
    ├── models/              # TypeScript tip tanımlamaları
    ├── navigaiton/          # Stack ve Tab navigasyonları
    ├── redux/
    │   ├── slices/          # Auth ve Favorites slice'ları
    │   ├── hooks.ts         # Tipli Redux hook'ları
    │   └── store.ts         # Redux store
    ├── screens/
    │   ├── auth/            # Giriş, kayıt ve şifre sıfırlama
    │   ├── onBoarding/      # Tanıtım ekranları
    │   ├── pokedex/         # Pokémon listesi
    │   ├── regions/         # Bölge ekranları
    │   ├── favorites/       # Favoriler
    │   └── profile/         # Profil ekranı
    ├── store/               # Statik Pokémon ve bölge verileri
    ├── styles/              # Ortak stiller
    ├── theme/               # Renk paleti ve tür renkleri
    └── utils/               # Yardımcı fonksiyonlar
```

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

- [Node.js](https://nodejs.org/) >= 22.11.0
- [React Native Environment Setup](https://reactnative.dev/docs/set-up-your-environment)
- **Android:** Android Studio ve Android SDK
- **iOS:** Xcode, Ruby ve CocoaPods (macOS gereklidir)

### 1. Projeyi klonla

```bash
git clone https://github.com/furkan-culha/RNpokedexx.git
cd RNpokedexx
```

### 2. Bağımlılıkları yükle

```bash
npm install
```

### 3. iOS bağımlılıklarını yükle

*Sadece iOS için gereklidir.*

```bash
bundle install
cd ios && bundle exec pod install && cd ..
```

### 4. Metro Bundler'ı başlat

```bash
npm start
```

### 5. Uygulamayı çalıştır

Yeni bir terminal açarak platformuna uygun komutu çalıştır:

**Android:**

```bash
npm run android
```

**iOS:**

```bash
npm run ios
```

## 📜 Kullanılabilir Komutlar

| Komut | Açıklama |
|---|---|
| `npm start` | Metro Bundler'ı başlatır. |
| `npm run android` | Android emülatöründe veya cihazda çalıştırır. |
| `npm run ios` | iOS simülatöründe çalıştırır. |
| `npm run lint` | ESLint ile kod kalitesini kontrol eder. |
| `npm test` | Jest testlerini çalıştırır. |

## 📝 Teknik Notlar

- **Veri Kaynağı:** Pokémon ve bölge verileri statik olarak `src/store/` dizininde tutulur. Herhangi bir API bağlantısı kullanılmaz.
- **Veri Saklama:** Kullanıcı ve favori bilgileri Redux store içerisinde bellekte tutulur. Kalıcı depolama henüz uygulanmamıştır; uygulama kapatıldığında veriler sıfırlanır.
- **Tür İkonları:** Pokémon türlerine ait SVG ikonları [duiker101/pokemon-type-svg-icons](https://github.com/duiker101/pokemon-type-svg-icons) reposundan alınmıştır.

## ⚖️ Yasal Uyarı

Bu proje tamamen eğitim ve kişisel geliştirme amacıyla oluşturulmuştur.

Pokémon adı, karakterleri, görselleri ve ilgili tüm marka hakları Nintendo, Game Freak ve The Pokémon Company'ye aittir. Bu proje söz konusu şirketlerle bağlantılı, onlar tarafından desteklenen veya resmî bir Pokémon ürünü değildir.
