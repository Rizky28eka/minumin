<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Minumin: drink shop app with a cart

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

Minumin is a small drink shop. The customer browses the menu, adds drinks to a cart that Provider keeps in sync, and moves between shop and cart with a bottom navigation bar.

**Product form:** a mobile app for Android and iOS. It is a UI and state management study, not a store.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |   |   |
|---|---|---|
| <img src="https://i.postimg.cc/02JZrfRt/Jepretan-Layar-2023-06-11-pukul-13-13-56.png" alt="Minumin 1" width="200" /> | <img src="https://i.postimg.cc/4xkPc9XX/Jepretan-Layar-2023-06-11-pukul-13-14-03.png" alt="Minumin 2" width="200" /> | <img src="https://i.postimg.cc/8zRHmzCM/Jepretan-Layar-2023-06-11-pukul-13-14-06.png" alt="Minumin 3" width="200" /> |

## Background

A cart is the simplest shared state in a shop app, which makes it a good first Provider exercise. This project keeps the cart in one model and lets the shop and cart pages read from it.

## Features

**Shop**
- Shop page with the drink menu.
- Add to cart with a confirmation message.

**Cart**
- Cart page that lists and removes items.
- Google-style bottom navigation between shop and cart.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.19.3 <3.0.0`) |
| State management | Provider |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.7 (Dart SDK `>=2.19.3 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/minumin.git
cd minumin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
