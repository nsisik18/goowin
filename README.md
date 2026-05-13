# Goowin — Cross-Platform Auction & Bidding Platform

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_FCM-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

> A production-grade, cross-platform online auction and bidding platform. Users browse live auctions for consumer electronics and real estate, place competitive bids, manage a points economy, and subscribe to a VIP membership tier — through a responsive web app and a native iOS/Android mobile app.

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Web Application](#web-application)
  - [Tech Stack](#web-tech-stack)
  - [Application Architecture](#web-application-architecture)
  - [Key Features & Pages](#web-key-features--pages)
  - [Internationalisation](#internationalisation)
- [Mobile Application](#mobile-application)
  - [Tech Stack](#mobile-tech-stack)
  - [Application Architecture](#mobile-application-architecture)
  - [Service & Data Layer](#service--data-layer)
  - [Key Features & Screens](#mobile-key-features--screens)
- [Cross-Platform Highlights](#cross-platform-highlights)
- [Source Code](#source-code)

---

## Overview

Goowin is a real-money auction platform where participants place unique bids on products and real estate. The platform is built across two independent client surfaces — a **Next.js 16 web application** and a **Flutter 3 mobile app** — both consuming a shared REST API backend. The system supports dual-language operation (English and Turkish), a gamified points economy, a VIP membership subscription flow, and push notifications via Firebase Cloud Messaging.

---

## System Architecture

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        WEB["🌐 Next.js 16 Web App<br/>App Router · React 19 · Tailwind v4<br/>next-intl · Radix UI · TanStack Query"]
        MOB["📱 Flutter 3 Mobile App<br/>iOS & Android<br/>MVVM · Provider · GetIt"]
    end

    subgraph Gateway["API Gateway"]
        AUTH["JWT Bearer Auth<br/>Accept-Language routing"]
        API["REST API Backend"]
    end

    subgraph Services["Platform Services"]
        FCM["Firebase Cloud Messaging<br/>(Push Notifications)"]
        IAP["In-App Purchase Service<br/>(iOS / Android)"]
        POSTCODE["postcodes.io API<br/>(UK Address Lookup)"]
    end

    subgraph MobLayers["Mobile Internal Layers"]
        VM["ViewModels<br/>(ChangeNotifier · Provider)"]
        REPO["Repository Layer<br/>(typed models · pagination)"]
        NET["NetworkService<br/>(GET · POST · PUT · DELETE · Multipart)"]
        SEC["flutter_secure_storage<br/>(encrypted token store)"]
        LOC["LocalStorageService<br/>(SharedPreferences)"]
    end

    subgraph WebLayers["Web Internal Layers"]
        RSC["React Server Components<br/>(Next.js fetch)"]
        RQ["TanStack React Query<br/>(client-side cache)"]
        RHF["react-hook-form<br/>(form validation)"]
        I18N["next-intl middleware<br/>(/[locale]/... routing)"]
    end

    WEB --> I18N --> RSC --> API
    WEB --> RQ --> API
    WEB --> RHF
    MOB --> VM --> REPO --> NET --> AUTH --> API
    NET --> SEC
    NET --> LOC
    API --> FCM --> MOB
    MOB --> IAP
    MOB --> POSTCODE
```

---

## Repository Structure

| Repository | Language / Framework | Target Platforms |
|---|---|---|
| `goo-win-web` | JavaScript · Next.js 16 · React 19 | Desktop & Mobile Browsers |
| `goo-win-mobile` | Dart · Flutter 3 | iOS · Android |

---

## Web Application

### Web Tech Stack

| Category | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI Library | React 19 |
| Language | JavaScript (ES2024) |
| Styling | Tailwind CSS v4 |
| Component Primitives | Radix UI (`Dialog`, `Slider`, `Switch`) |
| Carousel | `embla-carousel-react` |
| Forms & Validation | `react-hook-form` |
| Server State / Caching | `@tanstack/react-query` |
| Internationalisation | `next-intl` v4 |
| Linting | ESLint (flat config, `eslint-config-next`) |

### Web Application Architecture

```mermaid
graph LR
    subgraph Routing["Next.js App Router"]
        MW["Middleware<br/>next-intl locale detection"]
        LOCALE["[locale] Dynamic Segment<br/>/en/* and /tr/*"]
        LAYOUT["Root Layout<br/>Font · i18n provider · global CSS"]
    end

    subgraph Pages["Page Modules"]
        HOME["/ — Home<br/>Hero · Active Auctions · Leaderboard"]
        AUCTIONS["auctions/ — Listing"]
        AUC_DETAIL["auction/[id] — Product Auction"]
        PROP_DETAIL["auction-property/[id] — Real Estate"]
        MY_BIDS["my-bids/ + my-bids/[id]"]
        VIP["vip/ → purchase/ → success/<br/>vip/ → renew/ → success/"]
        POINTS["points-center/"]
        AUTH_PAGES["login · register · verify-phone<br/>verify-otp · complete-profile"]
        ACCOUNT["account · addresses · billing<br/>notifications · profile"]
    end

    subgraph Components["Component Architecture"]
        LAYOUT_C["layout/ — Section-level<br/>(Header · Footer · HeroSection<br/>ActiveAuctionsSection · LeaderboardSection…)"]
        FEATURES["features/ — Domain components<br/>(AuctionBidPanel · BidHistoryTable<br/>VIPPlanSection · PointsSummaryCard…)"]
        UI_C["ui/ — Primitives (Card…)"]
    end

    MW --> LOCALE --> LAYOUT --> Pages
    Pages --> Components
```

### Web Key Features & Pages

**Auction Flows**

The core bidding experience is handled by `AuctionBidPanel`, which supports manual and automatic bid modes. Users configure a bid count, minimum price, and maximum price ceiling. A separate `auction-property/[id]` route serves real estate auctions with dedicated detail and gallery components (`PropertyImageGallery`, `PropertyDetailsSection`, `PropertyBidCard`).

**VIP Membership**

A complete multi-step membership funnel spans three nested routes — `/vip`, `/vip/purchase`, `/vip/success` — and a parallel renewal flow at `/vip/renew`. The `VIPPlanSection`, `VIPComparisonSection`, and `VIPAdvantagesSection` components compose the upgrade experience.

**Points Economy**

`/points-center` exposes the user's points balance, transaction history, and redemption options. `EarnPointsSection` and `RedeemProductsSection` drive the gamification layer.

**Bid Management**

`/my-bids` lists all active and historical bids across a tabbed interface (`MyBidsTabs`). Each bid has a dedicated detail route rendering `BidDetailProductCard`, `BidStatisticsCard`, and `BidHistoryTable`.

**Authentication**

A phone-first auth flow: phone entry → OTP verification (`useOtpTimer` hook) → profile completion. Separate login and registration pages are wrapped in `AuthLayout`.

**Leaderboard**

`LeaderboardSection` on the homepage surfaces top bidders, driving the competitive dynamic of the platform.

### Internationalisation

The web app uses `next-intl` v4 with locale-prefixed routing (`/en/...`, `/tr/...`). Locale detection and redirects are handled by a Next.js middleware. Translation strings are stored in `/messages/en.json` and `/messages/tr.json`. The `LanguageSwitcher` component triggers client-side locale transitions without a full page reload.

---

## Mobile Application

### Mobile Tech Stack

| Category | Technology |
|---|---|
| Framework | Flutter 3 (Dart SDK ^3.9) |
| Architecture | MVVM (Model–View–ViewModel) |
| State Management | Provider (`ChangeNotifier`) |
| Dependency Injection | GetIt (service locator) |
| Networking | `http` package — custom `NetworkService` |
| Secure Storage | `flutter_secure_storage` v10 |
| Local Storage | `shared_preferences` |
| Image Handling | `cached_network_image` |
| OTP Input | `pinput` |
| Barcode / QR | `barcode_widget` |
| Media | `image_picker` |
| Permissions | `permission_handler` |
| Address Lookup | `postcodes.io` REST API |
| In-App Purchases | Custom `InAppPurchaseService` (iOS/Android) |
| Localisation | ARB files (`app_en.arb`, `app_tr.arb`) + `flutter_localizations` |
| Typography | Red Hat Display (9 weights, regular + italic) |
| Routing | Named routes with custom `FadePageRoute` transitions |

### Mobile Application Architecture

```mermaid
graph TB
    subgraph View["View Layer (Flutter Widgets)"]
        AUTH_V["Authentication<br/>Splash · Login · Register · OTP<br/>Phone Verify · Email Verify<br/>Forgot Password · New Password"]
        HOME_V["Home<br/>Home · Tenders · Auction Detail<br/>My Offers · Wallet · Notifications"]
        PROFILE_V["Profile<br/>Profile · Addresses · Orders<br/>VIP Membership · Points Center<br/>Champions League · Invite Friend<br/>Support · Cargo Tracking"]
        MAIN_V["Main Shell<br/>Custom Bottom Navigation Bar"]
    end

    subgraph VM_Layer["ViewModel Layer (ChangeNotifier)"]
        BASE_VM["BaseViewModel<br/>loading state · error streams<br/>handleNetworkResult helpers"]
        APP_VM["ApplicationViewModel"]
        USER_VM["UserViewModel"]
        STORE_VM["StoreViewModel"]
        ENUM_VM["EnumViewModel"]
        LOCALE_SVC["LocaleService<br/>(ChangeNotifier)"]
    end

    subgraph Repo_Layer["Repository Layer"]
        BASE_REPO["Repository (base)<br/>mapJson · mapListJson<br/>mapPaginationResultJson"]
        APP_REPO["ApplicationRepository"]
        USER_REPO["UserRepository"]
    end

    subgraph Service_Layer["Service Layer (GetIt singletons)"]
        NET_SVC["NetworkService<br/>GET · POST · PUT · DELETE<br/>Multipart POST/PUT<br/>Bearer JWT · Accept-Language"]
        SEC_SVC["flutter_secure_storage<br/>(access tokens)"]
        LOC_SVC["LocalStorageService<br/>(SharedPreferences)"]
        LOG_SVC["AppLoggerService"]
        ERR_SVC["GlobalErrorHandler<br/>(broadcast error streams)"]
        NOTIF_SVC["NotificationService (FCM)"]
        IAP_SVC["InAppPurchaseService"]
        POST_SVC["PostcodeService<br/>(postcodes.io)"]
    end

    View --> VM_Layer
    VM_Layer --> Repo_Layer
    Repo_Layer --> NET_SVC
    NET_SVC --> SEC_SVC
    NET_SVC --> LOC_SVC
    NET_SVC --> LOG_SVC
    ERR_SVC --> VM_Layer
```

### Service & Data Layer

**NetworkService** is the single HTTP client for the entire app. It wraps the `http` package and exposes typed `GET`, `POST`, `PUT`, `DELETE`, multipart `POST`, and multipart `PUT` methods. Every request automatically injects a `Bearer` JWT token (read from `flutter_secure_storage`) and an `Accept-Language` header derived from the active locale. On a 401 / expired-token condition, `_onLoginExpired()` clears local state, navigates to the login screen, and prevents duplicate dialogs via a guard flag.

**BaseViewModel** provides a reusable async-operation pattern to all ViewModels: `handleNetworkResult` for fire-and-forget callbacks, `handleNetworkResultWithData<T>` for typed success callbacks with deserialized models, and a nullable variant. All three manage loading state and route errors to a broadcast `Stream<AppError>` consumed by the view layer.

**Repository base class** handles JSON deserialization uniformly: `mapJson`, `mapListJson`, `mapJsonNullable`, and `mapPaginationResultJson` cover every response shape returned by the backend. `PaginationResult<T>` carries `total`, `pageNumber`, `pageSize`, `pageCount`, and a typed `data` list.

**Error handling** is centralised in `GlobalErrorHandler` and `ErrorMapper`. Errors are classified into `network`, `backend`, `validation`, and `general` types, and surfaced to the UI via per-ViewModel broadcast streams rather than scattered inline conditionals.

**PostcodeService** calls the `postcodes.io` public API to power UK address autocomplete during address creation, returning structured `PostcodeDetails` (parish, ward, district, region, country, lat/lng) with a `parseAddressComponents()` helper that maps the response to Address Line 1, Address Line 2, and Town/City fields.

### Mobile Key Features & Screens

**Authentication** — SMS OTP phone verification, email OTP verification, standard email/password login and registration, forgot-password / new-password flow, and a splash page that bootstraps app state and navigates based on auth status.

**Home & Auctions** — Home page with category grid, scrollable and unscrollable filter chips, active auction cards with countdown timers, and tender widgets. `TendersPage` lists all open auctions; `AuctionCardDetailPage` renders full item details and bid placement UI.

**Bidding & My Offers** — `MyOffersPage` aggregates participated tenders. `TenderDetailPage` and `TenderResultPage` deliver bid outcomes. Favourites management in `MyFavoritesPage`.

**Orders & Logistics** — `MyOrdersPage`, `OrderDetailPage`, full return flow (`ReturnProcessPage` → `ReturnRequestPage` → `ReturnLabelPage`), and `CargoTrackingPage` with barcode/QR code display.

**Wallet & Points** — `WalletPage` exposes balance and transaction history. `PointsCenterPage` drives the points gamification system.

**VIP Membership** — `VipMembershipPage` handles subscription and renewal using the native `InAppPurchaseService` for both iOS and Android.

**Competitive Layer** — `ChampionsLeaguePage` and `AllWinnersPage` surface leaderboard data to reinforce platform engagement.

**User Profile** — Address book with `PostcodeService` autocomplete, notification preferences, security settings, support request creation, and a friend-invite flow.

**Adaptive Layout** — On app start, `main.dart` reads physical screen dimensions and classifies the device as phone or tablet. Tablets unlock landscape orientation and apply a `1.2× text scale factor`; phones are locked to portrait. Breakpoints propagate via context extensions (`isSmallPhone`, `isMediumPhone`, `isLargePhone`, `isSmallTablet`, `isLargeTablet`).

---

## Cross-Platform Highlights

| Capability | Web (Next.js) | Mobile (Flutter) |
|---|---|---|
| Internationalisation | `next-intl` · JSON message files | ARB files · `flutter_localizations` |
| Auth pattern | Phone OTP + profile completion | Phone OTP + email OTP + password |
| Auction types | Products + Real Estate | Products + Tenders |
| VIP membership | Multi-step page funnel | Native IAP (iOS/Android) |
| Points / gamification | Points Center · Earn · Redeem | Points Center · Champions League |
| Push notifications | — | Firebase Cloud Messaging |
| Address management | Address pages | `PostcodeService` autocomplete |
| Secure token storage | Server-side / HTTP-only | `flutter_secure_storage` |
| Responsive design | Tailwind responsive utilities | Adaptive breakpoint system |
| Error handling | React Query error states | Broadcast error streams · `GlobalErrorHandler` |
| Routing | Next.js App Router (file-based) | Named routes · `FadePageRoute` |

---

## Source Code

Source code for both repositories is proprietary. Intellectual property rights are held by the commissioning company. This repository documents the system architecture, engineering decisions, and feature scope for portfolio purposes only.

---

<p align="center">Built with Next.js · Flutter · React · Tailwind CSS · Dart</p>
