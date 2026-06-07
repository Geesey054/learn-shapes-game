# 🎮 Learn Shapes - Flutter Game

Carruurtu waxay baranayaan noocyada qaabku adoo adeegsanaya drag & drop!

## 📱 Sida loo Shido

### 1. Flutter Install garee
```bash
# Haddaadan lahayn Flutter, ka dajiso:
# https://flutter.dev/docs/get-started/install

flutter --version
```

### 2. Project-ka Fur
```bash
cd learn_shapes
flutter pub get
flutter run
```

### 3. Build (Android APK)
```bash
flutter build apk --release
# APK: build/app/outputs/flutter-apk/app-release.apk
```

### 4. Build (iOS - Mac kaliya)
```bash
flutter build ios --release
```

## 🎯 Ciyaarka Sida Loogu Ciyaaro

1. **Aragtida** - Waxaad arkaysaa grid-ka leh qaabab madow (shadows)
2. **Jiido** - Qaab kasta ka jiido (drag) toolbar-ka hoose
3. **Rid** - Qaabka ku rid (drop) shadow-kiisa saxda ah
4. **Guul** - Marka aad dhammaysato dhammaan qaabaha, wicket-ka xiga!

## ✨ Features

- 🎨 **10 qaab** oo kala duwan (miraha, khudaarta, iwm)
- 🎚️ **Heer kala duwan** - adag ayuu noqdaa
- ⭐ **Score system** - dhibcaha kor u kac
- 🎉 **Xafladda guusha** - confetti iyo animations
- 🦔 **Dabeecad - Hedgehog** oo xiiso leh
- 🌟 **Dhaqdhaqaaqa** - floating items, bounce effects

## 📁 Fayl Kasta Waa Maxay

```
lib/
├── main.dart              # App bilowga
├── game_screen.dart       # Screen-ka ugu muhiimsan
├── shape_model.dart       # Qaabaha xogtooda
├── shadow_slot_widget.dart # Drop targets (madow)
├── draggable_item_widget.dart # Items la jiidi karo
├── celebration_overlay.dart   # Xafladda guusha
└── score_widget.dart      # Dhibcaha muuqaalka
```

## 🔧 Waxaad Ku Dari Kartaa

- 🔊 **Codad** - audioplayers package la isticmaalay
- 🌍 **Afaf badan** - Somali, English, Arabic
- 📊 **Heerarka badan** - levels 1-10
- 🎭 **Dabeecado** - animals, vegetables, fruits
