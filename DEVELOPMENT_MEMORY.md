# Development Memory

## 2026-02-16 Session Notes

- Quran page reading now uses `kfgqpc/hafs-wasat` page images.
- Ayah marker sync uses `assets/quran/pages/data.csv` anchors (`ayah_id,page,x,y`).
- Elif-Ba screen includes sequential tracking, progress locking, and offline audio pack download.

## Permanent Localization Rule

- All new user-facing text must ship in both Turkish (`tr`) and English (`en`).
- Do not add TR-only or EN-only UI labels.
- For new screens/components, always wire text through locale-aware logic (`LocaleService` or equivalent).

