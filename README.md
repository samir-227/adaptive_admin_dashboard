# Adaptive Admin Dashboard

A responsive Flutter admin dashboard that adapts its layout across mobile, tablet and desktop screen sizes.

## Features

- Adaptive layout with dedicated mobile, tablet and desktop views
- Dashboard overview with balance, income and expenses cards
- Income chart visualisation
- All-expenses section with expense item cards
- Quick invoice form
- Latest transactions list
- Custom drawer / side menu navigation

## Tech stack

- Flutter and Dart
- `fl_chart` for charts
- `expandable_page_view`, `flutter_svg` and `device_preview` for UI

## Architecture

The UI is organised into reusable widgets (cards, charts, invoice and transaction sections) with layout selection based on screen width, so each form factor gets a layout designed for it rather than a stretched mobile view.

## Getting started

```bash
flutter pub get
flutter run
```

## Author

Samir Medhat Elnawawy — https://github.com/samir-227
