# Tiny Teacher on the App Store: setup steps

The iPhone app builds from this repo (`ios/`). These steps get it onto TestFlight. Steps 1 to 4 need your Apple account, so they are yours.

1. **Enroll in the Apple Developer Program** (99 USD a year) at developer.apple.com/programs.
   - As an individual, your legal name shows as the seller on the App Store.
   - As an organization, the company name shows, but Apple needs a D-U-N-S number for it, which can take a few days.
2. **Create the app record** in App Store Connect > Apps > New App.
   - Platform iOS, name "Tiny Teacher: ABC & 123", bundle ID `com.tinyteacher.kids` (register it under Certificates, Identifiers & Profiles if it is not offered), SKU of your choice.
3. **Make an App Store Connect API key** in Users and Access > Integrations > App Store Connect API, with Admin access so the build can create its own signing certificate. Download the `.p8` file (Apple lets you download it only once) and note the Key ID and Issuer ID.
4. **Add four repository secrets** in GitHub: Settings > Secrets and variables > Actions.
   - `APPLE_TEAM_ID` (Membership page), `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8` (paste the whole .p8 file).
5. **Run "iPhone TestFlight upload"** from the Actions tab. It signs the app and uploads it. The build shows in App Store Connect > TestFlight after Apple processes it.

## Store listing notes

- Category: Education, plus the Kids Category with age band 5 and under. Kids apps may not use third-party analytics or ads, and links or purchases must sit behind a grown-up gate. Tiny Teacher has neither, and the grown-up corner is already behind holding the moon and a number question.
- App Privacy: "Data Not Collected". Photos, clips and settings stay on the device.
- Privacy policy URL: Apple needs a public web address for `docs/privacy-policy.html`.
- Screenshots: 6.9 inch iPhone and 13 inch iPad sizes.
