# Release Bugs/Risks and Rollback Plan

## Scope
- Android release `1.1.0+2`
- Channels: Internal testing first, then production.

## Main risks
1. Signing misconfiguration
- Symptom: AAB build/upload fails, or Play rejects artifact.
- Mitigation: Validate `android/key.properties`, keystore path, alias/passwords before build.

2. Versioning conflict
- Symptom: Play rejects upload due to duplicate `versionCode`.
- Mitigation: Always bump `versionCode` before every new upload.

3. UI localization regressions
- Symptom: Mixed RU/EN text or broken tests after translation updates.
- Mitigation: Run `flutter test test/` and smoke test on device.

4. Resource generation mismatch (icon/splash)
- Symptom: Old icon or incorrect splash on some API levels.
- Mitigation: Re-run icon/splash generators and test on Android 12+ and Android 8+.

5. Environment-dependent integration issues
- Symptom: Integration tests pass locally but fail on CI/emulator setup.
- Mitigation: Keep internal testing mandatory before broader rollout.

## Go/No-Go criteria
- `flutter test test/` is green.
- Release AAB built successfully.
- Internal testing release installed and smoke-tested by at least 2 testers.
- No P0/P1 issues open.

## Rollback triggers
- Crash rate spike after rollout.
- Login or core task flow blocked.
- Data loss/corruption symptoms.

## Rollback plan
1. Stop rollout in Play Console immediately.
2. If production already affected:
   - Promote last stable artifact (previous `versionCode`) as emergency release.
3. Tag incident:
   - Record root cause, impacted versions, and timeframe.
4. Hotfix branch:
   - Fix issue
   - Bump version (`versionCode` +1)
   - Re-run tests + smoke
   - Publish to internal testing first.

## Ownership
- Release owner: project maintainer.
- Decision SLA for rollback: within 30 minutes from confirmation of P0/P1 incident.

