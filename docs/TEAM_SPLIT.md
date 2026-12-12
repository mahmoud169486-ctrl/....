# Work Distribution — Shoply

Mobile Computing course project, three members.

The project is divided by layer and by file, so each member carries a large, clearly defined part
they can explain alone, with written integration points so the parts do not overlap.

---

## Overview

| Member | Role | Requirements | Files |
| --- | --- | --- | --- |
| Mohamed Emad Mohamed Abdel Aziz | Data layer and API integration, plus the home screen | 5, part of 2 and 6 | 11 |
| Mahmoud Ashraf Mohamed Al-Shaer | Application shell, navigation and animations, plus the details screen | 4, part of 1, 2 and 6 | 10 |
| Mahmoud Ibrahim Abu Al-Futuh Rizk | Forms and validation, favourites, and the profile screen | 3, part of 1, 2 and 4 | 8 |

---

## Member 1: Mohamed Emad Mohamed Abdel Aziz

**Role:** data layer and API integration, plus the home screen.

### Files owned

| File | Responsibility |
| --- | --- |
| `lib/models/product.dart` | `Product` model, `fromJson` and safe field readers |
| `lib/services/api_service.dart` | Product list, search and network error handling |
| `lib/screens/home_screen.dart` | `FutureBuilder` + `GridView` + categories + sorting |
| `lib/widgets/product_card.dart` | Product card in the grid, including `Hero` |
| `lib/widgets/product_image.dart` | Network image with loading and fallback states |
| `lib/widgets/price_text.dart` | Price display with the correct direction |
| `lib/widgets/rating_badge.dart` | Rating badge |
| `lib/widgets/loading_view.dart` | Loading indicator |
| `lib/widgets/error_view.dart` | Error state with a retry button |
| `lib/widgets/empty_state_view.dart` | Empty state |
| `lib/widgets/section_header.dart` | Section heading |

### Requirements covered

* Requirement 5 in full: `http`, a model with `fromJson`, `FutureBuilder`, a loading indicator, and an error state with a retry button.
* Requirement 2 in part: `GridView`, `Card`, `Stack`, `Container`, images.
* Requirement 6 in part: the `Hero` animation from the grid to the details screen.

### Must be able to explain

1. How JSON becomes a `Product`, and why safe readers are used.
2. The three states of a `FutureBuilder`: loading, error and data.
3. How retry calls the API again by replacing the future inside `setState`.
4. How products are filtered by category and sorted without another network call.

---

## Member 2: Mahmoud Ashraf Mohamed Al-Shaer

**Role:** application shell, navigation and animations, plus the details screen.

### Files owned

| File | Responsibility |
| --- | --- |
| `lib/main.dart` | Entry point |
| `lib/app.dart` | `MaterialApp`, theme, route registration, favourites service |
| `lib/routes/app_routes.dart` | Named routes, data passing, unknown route screen |
| `lib/screens/main_shell.dart` | `Scaffold`, `AppBar`, `Drawer`, `BottomNavigationBar`, exit dialog |
| `lib/screens/splash_screen.dart` | Splash screen and the `AnimationController` animation |
| `lib/screens/product_details_screen.dart` | Details, `SliverAppBar`, `Hero`, image dialog |
| `lib/theme/app_colors.dart` | Shared colour palette |
| `lib/theme/app_theme.dart` | Theme, text scale, input and button styles |
| `lib/widgets/store_app_bar.dart` | Shared app bar |
| `lib/widgets/favorite_button.dart` | Animated heart button |

### Requirements covered

* Requirement 1 in part: the splash screen and the overall screen shell.
* Requirement 2 in part: the theme, consistent colours and fonts, `Scaffold` + `AppBar`.
* Requirement 4 in full: named routes, data passing, `BottomNavigationBar`, `Drawer`, `AlertDialog`.
* Requirement 6 in part: `AnimationController`, `Hero`, and the `AnimatedContainer` and `AnimatedSwitcher` in the heart button.

### Must be able to explain

1. The difference between `Navigator.pushNamed` and `onGenerateRoute`, and how `arguments` carries data.
2. Why the main shell uses an `IndexedStack`.
3. How `AnimationController` works with `Tween` and `CurvedAnimation` on the splash screen.
4. How `Hero` works and why its tag must be unique within a screen.

---

## Member 3: Mahmoud Ibrahim Abu Al-Futuh Rizk

**Role:** forms and validation, favourites, and the profile screen.

### Files owned

| File | Responsibility |
| --- | --- |
| `lib/screens/search_screen.dart` | Search form, `TextFormField`, validation, API results |
| `lib/screens/profile_screen.dart` | User form, validation, statistics, about dialog |
| `lib/screens/favorites_screen.dart` | Favourites in a `ListView`, clear-all dialog |
| `lib/services/favorites_service.dart` | Add, remove and clear with `notifyListeners` |
| `lib/state/favorites_scope.dart` | Shares the service with every screen via `InheritedNotifier` |
| `lib/widgets/product_list_tile.dart` | Product row used in lists |
| `lib/utils/app_strings.dart` | All application text |
| `lib/utils/app_feedback.dart` | Shared `SnackBar` messages |

### Requirements covered

* Requirement 3 in full: `StatefulWidget` + `setState`, `Form` + `TextFormField` + validation, and buttons that change state.
* Requirement 1 in part: the favourites and profile screens.
* Requirement 4 in part: `AlertDialog` and `SnackBar`.
* Requirement 2 in part: `ListView`.

### Must be able to explain

1. How a `Form` works with `GlobalKey<FormState>` and `validator` functions.
2. The difference between `AutovalidateMode.onUserInteraction` and validating only on submit.
3. How `ChangeNotifier` and `InheritedNotifier` update every screen when a favourite is added.
4. How the favourites counter in the app bar updates without rebuilding the app.

---

## Integration points

| Integration point | Owner | Consumer |
| --- | --- | --- |
| `Product` and `ApiService` | Member 1 | Member 2 (details) and Member 3 (search) |
| `AppRoutes` and route names | Member 2 | Members 1 and 3 when opening details |
| `FavoritesService` and `FavoritesScope` | Member 3 | Member 2 (counter and heart button) |
| `AppColors` and `AppTheme` | Member 2 | Everyone |
| `AppStrings` | Member 3 | Everyone |

> **Presentation advice:** each member opens their own files and explains one key function, then
> moves to the running screen. Do not read code line by line, and do not present a file you cannot
> justify.
