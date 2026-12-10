# habitudes

A cross-platform habit tracker in Flutter. Product description in `README.md`.

## Commands

```bash
flutter pub get
flutter analyze
flutter test
cd android && ./gradlew :app:testDebugUnitTest   # native suite, needs JAVA_HOME on the Android Studio JBR
```

## Where things live

| Path                            | Holds                                                      |
| ------------------------------- | ---------------------------------------------------------- |
| `lib/data/repositories/`        | one repository per data type, the only mutator of its data |
| `lib/data/services/`            | stateless wrappers over platform and storage APIs          |
| `lib/domain/models/`            | immutable domain models                                    |
| `lib/ui/<feature>/view_models/` | UI logic for one view                                      |
| `lib/ui/<feature>/widgets/`     | the view and its sub-widgets                               |
| `lib/ui/core/ui/`               | widgets shared across features                             |
| `lib/config/theme.dart`         | `ColorScheme.fromSeed`, dynamic color on Android 12+       |
| `lib/routing/router.dart`       | `go_router` tree, view models created in route builders    |
| `testing/fakes/`                | in-memory fakes, a sibling of `test/` not a child          |

## Local shape worth knowing

- `test/` mirrors `lib/`. A root-level smoke test for `main.dart` is fine.
- Imports: `test/` → `lib/` and `testing/` → `lib/` use `package:`; `test/` → `testing/` and everything inside `lib/` are relative.
- Use-cases appear only where logic merges repositories or is reused across view models.

Flutter-wide architecture rules live outside this repo, in
`~/.config/kilo/instructions/flutter-architecture.md`. Kilo loads it through `.kilo/kilo.jsonc`;
any other agent should read it before touching `lib/`. It carries the layering, repository,
ViewModel, DI, routing, theming and testing conventions, so they are not repeated here.

## Done

`flutter analyze` reports no new issue against `main`, `flutter test` is green, and the native
suite (`cd android && ./gradlew :app:testDebugUnitTest`, `JAVA_HOME` on the Android Studio JBR) is
green when the change touches Kotlin. `lib/l10n/app_localizations*.dart` is generated: two
`GlobalCupertinoLocalizations` deprecation infos live there today and are not yours to fix.
