# Requirements Checklist — Shoply

Every requirement of the project mapped to the file and widget that satisfies it, plus how to
demonstrate it. Course: **Mobile Computing**. Application: **Shoply**.

> Verification status: `flutter analyze` reports no errors, and 10 automated tests pass (`flutter test`).
> Items marked ⚠️ still need a visual check after the first run on a real phone.

---

## Requirement 1: at least four screens

| # | Screen | File | Class | How to show it |
| --- | --- | --- | --- | --- |
| 1 | Splash | `lib/screens/splash_screen.dart` | `SplashScreen` | Launch the app: animated logo, then automatic navigation |
| 2 | Home | `lib/screens/home_screen.dart` | `HomeScreen` | Product grid after loading |
| 3 | Details | `lib/screens/product_details_screen.dart` | `ProductDetailsScreen` | Tap any product |
| 4 | Search | `lib/screens/search_screen.dart` | `SearchScreen` | Search icon in the app bar |
| 5 | Favorites | `lib/screens/favorites_screen.dart` | `FavoritesScreen` | Second tab |
| 6 | Profile | `lib/screens/profile_screen.dart` | `ProfileScreen` | Third tab |

Six screens against the four required. An extra fallback screen for an unknown route lives in
`lib/routes/app_routes.dart`.

---

## Requirement 2: user interface

| Item | File | Widget / method | Evidence |
| --- | --- | --- | --- |
| `Scaffold` + `AppBar` | `main_shell.dart`, `search_screen.dart`, `product_details_screen.dart` | `Scaffold` + `StoreAppBar` / `SliverAppBar` | An app bar on every screen |
| `Row` | `product_card.dart`, `product_details_screen.dart` | Rating and price row, `_SpecRow` | Horizontal rows inside cards |
| `Column` | `product_card.dart`, `home_screen.dart`, `profile_screen.dart` | `_WelcomeBanner`, `_StatTile` | Vertical layout |
| `Stack` | `product_card.dart`, `splash_screen.dart` | Image, heart and discount badge layered | Overlapping elements |
| `Container` | `rating_badge.dart`, `home_screen.dart` | `_CategoryChip`, `_StatTile` | Backgrounds, borders, shapes |
| `Padding` | `product_card.dart`, `home_screen.dart` | Around text and the grid | Inner spacing |
| `Card` | `product_card.dart`, `product_list_tile.dart`, `profile_screen.dart` | `_InfoCard` | White cards with a border |
| `GridView` | `home_screen.dart` | `SliverGrid` + `SliverGridDelegateWithFixedCrossAxisCount` | Two columns on a phone, four on a tablet |
| `ListView` | `favorites_screen.dart`, `search_screen.dart`, `profile_screen.dart` | `ListView.builder` | Scrollable lists |
| Text styles | `app_theme.dart` | `AppTheme.textTheme` | The same sizes on every screen |
| Icons | all screens | `Icon(Icons.…)` | Search, heart and star icons |
| Images | `product_image.dart` | `Image.network` + `loadingBuilder` + `errorBuilder` | Product images from the internet |
| Buttons | `app_theme.dart`, `search_screen.dart` | `ElevatedButton`, `OutlinedButton`, `TextButton`, `IconButton`, `ActionChip` | Different button styles |
| Consistent colours and fonts | `app_colors.dart`, `app_theme.dart` | `AppColors`, `AppTheme.light` | One source for every screen |
| No overflow | all files | `maxLines` + `overflow`, `Expanded`/`Flexible`, `Wrap` for prices, `mainAxisExtent` for the grid | ✓ tested at 360×640 |

---

## Requirement 3: interaction

| Item | File | Method / widget | Evidence |
| --- | --- | --- | --- |
| `StatefulWidget` + `setState` | `home_screen.dart` | `_selectCategory`, `_openSortSheet`, `_reload` | Tap a category: the grid changes instantly |
| `StatefulWidget` + `setState` | `search_screen.dart` | `_runSearch` | Search: results change |
| `StatefulWidget` + `setState` | `profile_screen.dart` | `_saveProfile` | Save: the name at the top updates |
| `StatefulWidget` + `setState` | `main_shell.dart` | `_selectTab` | Switching tabs |
| `StatefulWidget` + `setState` | `splash_screen.dart` | `_controller.forward()` | Logo animation |
| `Form` + `TextFormField` + validation | `search_screen.dart` | `Form` + `_validateQuery` | Tap search with an empty field |
| `Form` + `TextFormField` + validation | `profile_screen.dart` | `Form` + `_validateName` / `_validateEmail` / `_validatePhone` | Enter an invalid email or a short phone number |
| Button that changes state | `favorite_button.dart` | `FavoritesService.toggle` + `AnimatedContainer` | The heart fills and the counter increments |
| Button that changes state | `home_screen.dart` | `_CategoryChip.onTap` | The visible content changes |

---

## Requirement 4: navigation

| Item | File | Details | Evidence |
| --- | --- | --- | --- |
| Named routes | `routes/app_routes.dart` | `splash`, `main`, `productDetails`, `search` | All navigation uses names |
| Route registration | `app.dart` | `initialRoute` + `onGenerateRoute` | — |
| Passing data | `product_card.dart` → `app_routes.dart` → `product_details_screen.dart` | `pushNamed(..., arguments: product)` then `ProductDetailsScreen(product: arguments)` | Details shows the tapped product's data |
| `BottomNavigationBar` | `main_shell.dart` | Three tabs + `IndexedStack` | The bottom bar |
| `Drawer` | `main_shell.dart` | `_AppDrawer` | Swipe from the edge |
| `AlertDialog` | `main_shell.dart`, `favorites_screen.dart`, `profile_screen.dart` | `_confirmExit`, `_confirmClear`, `_showAboutDialog` | Back button on the home screen |
| `SnackBar` | `utils/app_feedback.dart` | `AppFeedback.showSnackBar` | Add a product to favourites |
| `BottomSheet` | `home_screen.dart` | `showModalBottomSheet` in `_openSortSheet` | The sort button above the grid |

---

## Requirement 5: API

| Item | File | Details | Evidence |
| --- | --- | --- | --- |
| `http` package | `pubspec.yaml`, `api_service.dart` | `http: ^1.2.2` + `_client.get(...)` | — |
| Live endpoint | `api_service.dart` | `https://dummyjson.com/products` | Real data with no key |
| Model with `fromJson` | `models/product.dart` | `Product.fromJson(Map<String, dynamic>)` | Explain the JSON conversion |
| `FutureBuilder` | `home_screen.dart`, `search_screen.dart` | `FutureBuilder<List<Product>>` | — |
| Loading indicator | `widgets/loading_view.dart` | `CircularProgressIndicator` | Disable the network before opening |
| Error state with a message | `widgets/error_view.dart`, `api_service.dart` | `ErrorView` + `ApiException` | A readable message instead of a raw error |
| Retry button | `widgets/error_view.dart` | `onRetry: _reload` | Reconnect and tap "Try again" |

---

## Requirement 6: animations

| Animation | File | Type | Evidence |
| --- | --- | --- | --- |
| `AnimatedContainer` | `favorite_button.dart`, `home_screen.dart` | Implicit | The button colour eases on change |
| `AnimatedOpacity` | `product_details_screen.dart` | Implicit | The action bar fades in |
| `AnimatedSwitcher` | `favorite_button.dart`, `main_shell.dart` | Implicit | The icon and counter swap with a scale transition |
| `Hero` | `product_card.dart` + `product_details_screen.dart` | Shared element | The image flies and grows into the details screen |
| `AnimationController` | `splash_screen.dart` | Explicit (bonus) | The splash logo fades, scales and slides |

---

## Requirement 7: code quality

| Item | Details | Evidence |
| --- | --- | --- |
| Split into folders | `models`, `services`, `state`, `routes`, `theme`, `utils`, `screens`, `widgets` | The folder tree |
| One file per screen | 7 files in `screens/` | — |
| Reusable widgets | 11 widgets in `widgets/` | `ProductCard` and `ProductListTile` |
| Clear naming | `Product`, `FavoritesService`, `fetchProducts`, `_validateEmail` | — |
| Comments | A short comment above every class and important method | — |
| Text in one place | `utils/app_strings.dart` | No scattered strings |
| Analysis rules | `analysis_options.yaml` | `flutter analyze` |
| Runs without errors | `flutter analyze` + `flutter test` | ✓ no errors, 10 passing tests |

---

## Still to confirm after the first run (⚠️)

These can only be confirmed on a real device:

1. **APK build:** not built here, because the preparation environment has no Android SDK.
2. **Real device run:** animations and images loading over a real network.
3. **Landscape orientation and an enlarged system font:** manual check.
4. **Screenshots:** capture them on the phone and insert them in the documentation.

---

## Likely questions and short answers

| Question | Answer |
| --- | --- |
| Why `FutureBuilder` and not just `setState`? | It manages the loading, error and data states instead of three hand-written variables. |
| Why `InheritedNotifier` for favourites? | Favourites are used on four screens, so sharing them through the widget tree beats passing them through every route. |
| Why no `Hero` on the favourites screen? | It stays alive inside the `IndexedStack` next to the home grid, and duplicate hero tags in one tree cause an error. |
| Why `IndexedStack`? | To keep each screen's state and scroll position when switching tabs. |
| How is overflow prevented? | `maxLines` and `overflow` on long text, `Expanded`/`Flexible`, `Wrap` for prices, and a computed grid tile height. |
| How are network errors handled? | `ApiService` converts every failure into an `ApiException` with a readable message, which `ErrorView` displays with a retry button. |
| Why dummyjson? | Free, keyless, realistic data, and it supports search and category endpoints. |
| How is data passed between screens? | Through the `arguments` of `pushNamed`, read in `onGenerateRoute` and passed to the screen constructor. |
| Where is the model? | `lib/models/product.dart`, with `fromJson` for the conversion. |
| What happens if an image fails? | `errorBuilder` in `ProductImage` shows a placeholder icon instead of an empty box or a crash. |
