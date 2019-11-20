# App Center Roadmap 2019

## Summary

These are examples of some of the work we will be focusing on this calendar year. We continuously tune the plan based on feedback and we will provide more detail in each of our [monthly iteration plans](https://github.com/Microsoft/appcenter/wiki/Iteration-Plans). Please follow along and let us know what you think!

Legend of annotations:

| Mark | Description |
| ------------- | ------------- |
| :white_large_square: | work not started |
| :white_large_square: :runner: | on-going work |
| :ballot_box_with_check: | work completed |
| :muscle: | stretch goal |


## Themes

Our roadmap covers the following themes:
- performance, scalability, serviceability, security
- smoothly transitioning HockeyApp users to App Center
- creating next generation Azure mobile services
- better supporting our existing repositories
- improving documentation and samples

## General

- First-class UWP and WPF support for Identity, Storage and Push Services
* :muscle: Add .NET Core 3 support
* :muscle: Add support for progressive web apps and single page apps

## HockeyApp
Continue to improve support for the current HockeyApp user scenarios until the shutdown date.

- [x] Unity platform support
- [x] Add support to indicate the environment or release type of an app [[#120](../issues/120)]
- [x] First-class WinForms and WPF support for Diagnostics, Analytics and Distribution
- [x] App Center SDK Carthage support
- [ ] :runner: Add AAD support for organizations and shared distribution groups
- [ ] :runner: Custom apps platform support

### Distribution
- [x] Shared Distribution Groups for organizations
- [x] Migrate Android tester app to use App Center infrastructure
- [x] Daily Digest Notifications for Distribution
- [x] Improved fastlane plugin and released v1.0
- [x] Release to individual testers and multiple distribution groups [[#10](../issues/10)]
- [x] Silent notifications when releasing [[#122](../issues/122)]
- [X] Download releases from install portal on unsupported platform [[#82](../issues/82)]
- [X] Disable in-app update when in guided access mode [[#46](../issues/46)]
- [X] Disable releases [[#121](../issues/121)]
- [x] Upload .msi and .zip for WPF and WinForms apps
- [x] Allow upload of .dmg and .pkg files for macOS [[#886](../issues/886)]
- [x] In-app update through public distribution groups is not supposed to require log-in [[#182](../issues/182)]
- [x] Sparkle support (in-app updates) for macOS beta distribution [[#202](../issues/202)]
- [x] Externally hosted builds
- [x] Deep link for release versions
- [ ] Access to latest 50 releases for testers 

### Diagnostics
- [x] ProGuard support
- [x] Android NDK support
- [x] Search for crashes by user ID [[#4](../issues/4)]
- [x] Filter crash and error groups by build number [[#133](../issues/133)]
- [x] Support for tvOS
- [x] Support WPF and WinForms apps
- [x] SDK method to detect low memory signal
- [x] Support sideloaded UWP apps
- [x] Catch crashes in iOS and macOS extensions [[#687](../issues/687)]
- [x] API to upload custom crashes [[#31](../issues/31)]
- [x] Search by exception type
- [x] Handled exceptions for Android apps [[#827](../issues/827)]
- [x] Attachments for errors
- [x] Support deobfuscation for R8/D8 [[#698](../issues/698), [#458](../issues/458)]
- [ ] :runner: Upload Apple crash logs manually [[#289](../issues/289)]
- [ ] :runner: View unsymbolicated crashes info [[#110](../issues/110)]
- [ ] :runner: Show unsymbolicated crashes and include in total counts [[#110](../issues/110), [#939](../issues/939)]
- [ ] :runner: Process .so files for NDK Crash symbolication [[#1160](../issues/1160)]
- [ ] Equivalent method for setting BitCrashManagerCallbacks [[#1719](https://github.com/microsoft/appcenter-sdk-apple/issues/1719)]
- [ ] Support deobfuscation for DexGuard [[#220](../issues/220)]

### Transition
Create a migration path into App Center for current HockeyApp users.
- [x] Stage 1: Your HockeyApp data in App Center
- [x] Stage 2: Move apps from HockeyApp to App Center [[#230](../issues/230)]
- [x] Stage 3: Switch user and accounts management from HockeyApp to App Center

## Auth 
- [x] Connect an Azure Active Directory B2C identity management provider
- [ ] :runner: Support for React Native and Unity platforms
- [ ] Bring your own identity management provider support (e.g. Auth0 and Firebase Authentication)
- [ ] Connect an Azure Active Directory identity management provider
- [ ] Free tier without an Azure subscription
- [ ] End-user profile dashboards with cross-service integrations

## Data
* [ ] Free tier without an Azure subscription
* [x] Connect or create an Azure Cosmos database
* [x] User configuration and profile record store
* [ ] Visual data browser for stored information
* [ ] Visual metric browser for throughput and latency monitoring
* [ ] Collaborate on collection documents
* [ ] Real-time document storage updates
* [x] Off-line write support
* [ ] Client conflict resolution

## File Storage
* [ ] Manage app resources with Azure blob storage and CDN
* [ ] Upload and download user-generated content 

## Push
* [ ] Tighter coupling with Azure Notification Hubs
* [ ] Export for installation device metadata