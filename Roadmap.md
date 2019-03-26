# App Center Roadmap 2019

## Summary

These are examples of some of the work we will be focusing on this calendar year. We continuously tune the plan based on feedback and we will provide more detail in each of our [monthly iteration plans](https://github.com/Microsoft/appcenter/wiki/Iteration-Plans). Please follow along and let us know what you think!

Legend of annotations:

| Mark | Description |
| ------------- | ------------- |
| bullet | work not started |
| check mark | work completed |
| :runner: | on-going work |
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
Continue to improve support for the current HockeyApp user scenarios.

- [x] Unity platform support
- [ ] :runner: Add support to indicate the environment or release type of an app [[#120](../issues/120)]
- [ ] First-class UWP and WPF support for Diagnostics, Analytics and Distribution
- [ ] App Center SDK Carthage support

### Distribution
- [x] Shared Distribution Groups for organizations
- [x] Migrate Android tester app to use App Center infrastructure
- [x] Daily Digest Notifications for Distribution
- [x] Release to individual testers and multiple distribution groups [[#10](../issues/10)]
- [x] Silent notifications when releasing [[#122](../issues/122)]
- [ ] :runner: Download releases from install portal on unsupported platform [[#82](../issues/82)]
- [ ] :runner: Disable in-app update when in guided access mode [[#46](../issues/46)]
- [ ] :runner: Disable releases [[#121](../issues/121)]
- [ ] In-app update through public distribution groups is not supposed to require log-in [[#182](../issues/182)]
- [ ] Sparkle support (in-app updates) for macOS beta distribution
- [ ] Upload .dmg files for macOS
- [ ] Custom apps platform support
- [ ] Externally hosted builds
- [ ] Integrate install page with developer portal
- [ ] Download page (deep link) for a specific version

### Diagnostics
- [x] ProGuard support
- [x] Android NDK support
- [x] Search for crashes by user ID [[#4](../issues/4)]
- [ ] Upload custom crash API
- [ ] :runner: Filter crash and error groups by build number [[#133](../issues/133)]
- [ ] :runner: Support for tvOS

### Migration
Create a migration path into App Center for current HockeyApp users.
- [x] Stage 1: Your HockeyApp data in App Center
- [ ] :runner: Stage 2: Move single apps from HockeyApp to App Center
- [ ] :runner: Stage 3: Move entire accounts to App Center including all apps

# Services
* :runner: Continue to add and support mobile and desktop platform changes for our existing services
* :runner: Introduce new identity, storage and compute backend services for mobile application development
* :runner: Overhaul the Push service with simpler interfaces and more capabilities
* GA all backend services including Push
