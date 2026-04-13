# Permissions and Privacy Notes

## Current status (Android)
- Camera: not used, no permission requested.
- Photos/Media: not used, no permission requested.
- Notifications: not used, no permission requested.

`android/app/src/main/AndroidManifest.xml` does not declare sensitive runtime permissions.

## Privacy text (for store/testing notes)
This app does not collect personal data from camera, photo gallery, or push notifications.  
Authentication and task data in the current build are based on local/fake test data flows.

## If permissions are added later
- Add explicit in-app rationale text before permission prompt.
- Update this document and Play Console Data safety form.
- Add QA checks for allow/deny flows.

