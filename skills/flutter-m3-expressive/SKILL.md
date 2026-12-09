---
name: flutter-m3-expressive
description: >
  Build Flutter UI with the third-party `material_3_expressive` package (M3E* widgets: buttons, FAB,
  chips, sliders, pickers, cards, carousels, dialogs, sheets, app bars, tabs, nav bar, search) with
  spring motion, shape morphing and M3EThemeData theming. Use in Flutter projects when the user wants
  Material 3 Expressive, "M3E", expressive Flutter components, or Flutter UI that follows MD3 spec.
  Pair with the `material-3` skill for design rules, tokens and audits.
---

# Flutter · Material 3 Expressive (M3E)

`material_3_expressive` is a **third-party** package (paadevelopments, v1.2.4 when bundled). Flutter has no official
M3 Expressive support yet (per m3.material.io). Repo: https://github.com/paadevelopments/material_3_expressive

## How to use this skill

1. **Design rules / tokens / audit** → load the `material-3` skill. This skill covers only the Flutter widget API.
2. **Widget API** → read `references/m3e-llms.txt` (index, 79 lines) first, then grep
   `references/m3e-llms-full.txt` for the widget you need (`grep -n "#### M3EButton" ...`). Do not guess
   constructor params; that file has a snippet for every widget plus a Flutter→M3E migration table.
3. **Check the project before adding it:**
   - Requires Flutter `>=3.47.0` (Dart `^3.13.0`) as of v1.2.4. Run `flutter --version`; if older, tell the user rather than upgrading the SDK silently.
   - Newer versions import `package:material_ui/material_ui.dart` instead of `package:flutter/material.dart`. Follow whichever the bundled reference says, and check pub.dev if the installed version differs.
   - Install per project: `flutter pub add material_3_expressive` (only when the user wants it in that project).

## Setup essentials

```dart
import 'package:material_3_expressive/material_3_expressive.dart';

M3EMaterialApp(
  data: M3EThemeData.light(seedColor: Colors.indigo), // dark variant + dynamic color supported
  home: const HomePage(),
);
// or wrap a subtree: M3ETheme(data: ..., child: ...)
// read tokens: M3ETheme.of(context)
// per-component customization: the M3E*Theme fields on M3EThemeData
```

## Rules

- Prefer `M3E*` widgets over stock Material widgets once a project adopts the package; don't mix both for the same component.
- Colors/shapes/type come from `M3ETheme.of(context)`. Never hard-code hex or radii.
- Keep the built-in spring motion, state layers, focus rings and haptics; don't override them with fixed-curve animations.
- The bundled reference is a snapshot. If an API is missing or a build error contradicts it, check the live
  https://paadevelopments.github.io/material_3_expressive/llms-full.txt or pub.dev docs.
