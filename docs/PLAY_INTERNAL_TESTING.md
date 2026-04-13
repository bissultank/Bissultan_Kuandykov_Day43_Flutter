# Play Console Internal Testing

## Preconditions
- You have Play Console access for the app package.
- Release AAB is built: `build/app/outputs/bundle/release/app-release.aab`.
- Version code is higher than previous upload.

## Steps
1. Open Play Console -> your app.
2. Go to `Testing` -> `Internal testing`.
3. Create release:
   - Upload `app-release.aab`
   - Add release notes (RU/EN short summary).
4. Review and roll out to internal testing.
5. Add testers:
   - By email list or Google Group.
6. Share opt-in link with testers.

## Minimal release notes template
- RU:
  - Исправления стабильности.
  - Обновлён интерфейс на русском.
  - Подготовка релизной сборки и тестовой публикации.
- EN:
  - Stability improvements.
  - Russian UI text updates.
  - Release build and internal testing preparation.

## Verification after rollout
- Install from internal testing link.
- Validate smoke flow:
  - Login -> tasks list -> add task -> logout.
- Collect feedback within 24-48 hours before production rollout.

