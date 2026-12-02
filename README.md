# MultilanguageApp

> A Flutter demo for switching the app language (English / Arabic) with GetX. The selected language is saved on device.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![GetX](https://img.shields.io/badge/GetX-3.26.0-8A2BE2)
![Languages](https://img.shields.io/badge/Languages-EN%20%2F%20AR-007A33)

## What is it?

A small demo app that shows how to switch languages in Flutter: one screen with a greeting and a language dropdown. Pick English or Arabic and the greeting changes instantly - and the choice is remembered the next time the app opens.

## Features

- Switch between English and Arabic from a dropdown
- The greeting updates instantly (`Welcome` / `مرحباً`)
- Selected language is saved on device and restored on startup

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Localization | GetX `Translations` (`get` 3.26.0) |
| Storage | `get_storage` 1.4.0 (saves the language key) |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/MultilanguageApp.git
cd MultilanguageApp
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart               # GetMaterialApp with translations
  home_page.dart          # The single screen + language dropdown
  localization_service.dart  # Locales, language keys, save/load
  lang/
    en_US.dart            # English strings
    ar_AE.dart            # Arabic strings
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
