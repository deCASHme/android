# CLAUDE.md - AI Assistant Guide for ArcaneChat Android

This document provides comprehensive guidance for AI assistants working with the ArcaneChat Android codebase. It covers the project structure, development workflows, conventions, and best practices.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Technology Stack](#technology-stack)
4. [Build System & Configuration](#build-system--configuration)
5. [Development Environment Setup](#development-environment-setup)
6. [Code Architecture](#code-architecture)
7. [Development Workflows](#development-workflows)
8. [Coding Conventions](#coding-conventions)
9. [Testing](#testing)
10. [Release Process](#release-process)
11. [Common Development Tasks](#common-development-tasks)
12. [WebXDC Support](#webxdc-support)
13. [Important Patterns](#important-patterns)
14. [Troubleshooting](#troubleshooting)

---

## Project Overview

**ArcaneChat** is a Delta Chat Android client built on top of the official Delta Chat client with several improvements. It is a messenger app that uses email infrastructure for secure, decentralized communication.

- **Website**: https://arcanechat.me
- **Based on**: [Delta Chat Android](https://github.com/deltachat/deltachat-android)
- **Core Library**: [Modified Chatmail Core](https://github.com/ArcaneChat/core)
- **Distribution**: Google Play Store, F-Droid, GitHub Releases

### Key Features

- Email-based messaging (works with any email provider)
- End-to-end encryption
- No central server required
- WebXDC app support with ArcaneChat-specific extensions
- Offline-first design
- Multi-account support

---

## Repository Structure

```
android/
├── .github/                    # GitHub workflows, issue templates, copilot instructions
├── docs/                       # Documentation (F-Droid, Play Store guides)
├── fastlane/                   # App store metadata and screenshots
├── gradle/                     # Gradle wrapper files
├── jni/                        # Native code integration
│   ├── deltachat-core-rust/   # Rust core library (submodule)
│   ├── dc_wrapper.c            # JNI wrapper for core library
│   ├── Android.mk              # NDK build configuration
│   └── Application.mk          # NDK application settings
├── libs/                       # Native library outputs (.so files)
├── scripts/                    # Build and development scripts
├── src/
│   ├── androidTest/            # Instrumented tests (UI tests, benchmarks)
│   ├── foss/                   # F-Droid flavor-specific code
│   ├── gplay/                  # Google Play flavor-specific code
│   └── main/                   # Main application code
│       ├── java/
│       │   ├── chat/delta/rpc/ # JSON-RPC bindings (generated)
│       │   ├── com/
│       │   │   ├── b44t/messenger/  # Core integration (DcContext, DcMsg, etc.)
│       │   │   └── codewaves/       # Additional utilities
│       │   └── org/thoughtcrime/securesms/  # Main UI code
│       │       ├── accounts/    # Account management
│       │       ├── animation/   # UI animations
│       │       ├── attachments/ # Media handling
│       │       ├── calls/       # Audio/Video calls
│       │       ├── components/  # Reusable UI components
│       │       ├── contacts/    # Contact management
│       │       ├── database/    # Database helpers
│       │       ├── geolocation/ # Location sharing
│       │       ├── imageeditor/ # Image editing
│       │       ├── messagerequests/ # Message request handling
│       │       ├── mms/         # MMS/media handling
│       │       ├── notifications/ # Notification system
│       │       ├── permissions/ # Permission handling
│       │       ├── preferences/ # Settings UI
│       │       ├── providers/   # Content providers
│       │       ├── proxy/       # Proxy support
│       │       ├── search/      # Search functionality
│       │       ├── util/        # Utility classes
│       │       └── video/       # Video handling
│       ├── res/                 # Android resources
│       └── AndroidManifest.xml
├── store/                       # App store graphics
├── build.gradle                 # Main build configuration
├── gradle.properties            # Gradle properties
├── proguard-rules.pro          # ProGuard configuration
├── settings.gradle             # Gradle settings
├── Dockerfile                  # Docker build environment
├── flake.nix                   # Nix development environment
└── zapstore.yaml               # Zapstore configuration
```

### Important Files

- **build.gradle**: Main build configuration with dependencies, flavors, and build types
- **BUILDING.md**: Detailed build setup instructions
- **CONTRIBUTING.md**: Contribution guidelines and conventions
- **RELEASE.md**: Complete release process checklist
- **proguard-rules.pro**: ProGuard/R8 obfuscation and optimization rules
- **google-services.json**: Firebase configuration (gplay flavor only)

---

## Technology Stack

### Core Technologies

- **Language**: Java 8 (sourceCompatibility and targetCompatibility set to VERSION_1_8)
- **Min SDK**: 21 (Android 5.0 Lollipop)
- **Target SDK**: 35 (Android 15)
- **Compile SDK**: 35
- **Build System**: Gradle 8.11.1
- **NDK Version**: 27.0.12077973
- **Native Library**: Rust (deltachat-core-rust via JNI)

### Key Dependencies

#### AndroidX Libraries
- `androidx.appcompat:appcompat:1.7.1`
- `androidx.multidex:multidex:2.0.1`
- `androidx.lifecycle:lifecycle-extensions:2.2.0`
- `androidx.work:work-runtime:2.9.1`
- `com.google.android.material:material:1.12.0`

#### ArcaneChat-Specific Dependencies
- `io.noties.markwon:core:4.6.2` - Markdown rendering
- `com.airbnb.android:lottie:4.2.2` - Lottie animations

#### Media & UI
- `com.google.android.exoplayer:exoplayer-core:2.19.1` - Video/audio playback
- `com.github.bumptech.glide:glide:4.16.0` - Image loading
- `com.github.Baseflow:PhotoView:2.3.0` - Image zoom
- `com.caverock:androidsvg-aar:1.4` - SVG support

#### Utilities
- `com.google.zxing:core:3.3.0` - QR code support
- `com.fasterxml.jackson.core:jackson-databind:2.11.1` - JSON parsing
- `com.google.guava:guava:31.1-android` - Google utilities

#### Google Play Services (gplay flavor only)
- `com.google.firebase:firebase-messaging:24.1.2` - Push notifications

#### Testing
- `junit:junit:4.13.2`
- `org.assertj:assertj-core:3.27.3`
- `org.mockito:mockito-core:5.18.0`
- `androidx.test.espresso:espresso-core:3.7.0`

---

## Build System & Configuration

### Build Flavors

The app has two product flavors:

#### 1. **foss** (F-Droid)
- Application ID: `chat.delta.lite`
- No Google Play Services
- Open-source only dependencies
- Released on F-Droid

#### 2. **gplay** (Google Play)
- Application ID: `com.github.arcanechat`
- Firebase Cloud Messaging enabled
- Released on Google Play Store, GitHub

### Build Types

#### Debug
- ProGuard/R8 enabled (`minifyEnabled true`)
- Application ID suffix: `.beta`
- Uses debug keystore (customizable via `DC_DEBUG_STORE_FILE`)
- Test ProGuard rules applied

#### Release
- ProGuard/R8 enabled (`minifyEnabled true`)
- Requires signing configuration in `~/.gradle/gradle.properties`:
  ```properties
  DC_RELEASE_STORE_FILE=/path/to/keystore.jks
  DC_RELEASE_STORE_PASSWORD=your_store_password
  DC_RELEASE_KEY_ALIAS_FDROID=fdroid_key_alias
  DC_RELEASE_KEY_ALIAS_GPLAY=gplay_key_alias
  DC_RELEASE_KEY_PASSWORD=your_key_password
  ```

### Architecture Builds

The app supports multiple CPU architectures:
- `armeabi-v7a` (32-bit ARM)
- `arm64-v8a` (64-bit ARM)
- `x86` (32-bit Intel)
- `x86_64` (64-bit Intel)

APK splits are generated for each architecture plus a universal APK.

### Version Numbering

- **versionCode**: Auto-calculated as `base_version * 10 + architecture_code`
  - Architecture codes: armeabi-v7a=1, arm64-v8a=2, x86=3, x86_64=4
- **versionName**: Semantic versioning (e.g., "2.25.0")

---

## Development Environment Setup

### Prerequisites

1. **Java Development Kit (JDK) 8 or higher**
2. **Android SDK** with:
   - SDK Platform 35 (Android 15)
   - Build Tools
   - NDK 27.0.12077973
3. **Rust toolchain** (via rustup)
4. **Git** with submodule support

### Setup Methods

#### Method 1: Using Nix (Recommended)

```bash
# Install Nix with Flakes (Lix installer)
# Follow: https://lix.systems/install/

# Enter development environment
nix develop

# Build native libraries
scripts/ndk-make.sh

# Build APK
./gradlew assembleDebug
```

#### Method 2: Using Docker/Podman

```bash
# Build container image
podman build --build-arg UID=$(id -u) --build-arg GID=$(id -g) . -t deltachat-android

# Run container
podman run --userns=keep-id -it --name deltachat -v $(pwd):/home/app:z -w /home/app localhost/deltachat-android

# Inside container: Install toolchains and build
scripts/install-toolchains.sh
scripts/ndk-make.sh
./gradlew assembleDebug
```

#### Method 3: Manual Setup

1. **Clone repository with submodules**:
   ```bash
   git clone --recursive https://github.com/ArcaneChat/android
   cd android
   ```

2. **Install Rust toolchains**:
   ```bash
   scripts/install-toolchains.sh
   ```

3. **Configure NDK environment** (add to `.bashrc`):
   ```bash
   export ANDROID_NDK_ROOT=${HOME}/Android/Sdk/ndk/27.0.12077973
   export PATH=${PATH}:${ANDROID_NDK_ROOT}/toolchains/llvm/prebuilt/linux-x86_64/bin/:${ANDROID_NDK_ROOT}
   ```

4. **Build native libraries**:
   ```bash
   scripts/ndk-make.sh
   ```
   Note: First build takes significant time (builds for all architectures)

5. **Build APK**:
   ```bash
   ./gradlew assembleDebug
   ```

### Build Outputs

- Debug APKs: `build/outputs/apk/gplay/debug/` and `build/outputs/apk/foss/debug/`
- Release APKs: `build/outputs/apk/gplay/release/` and `build/outputs/apk/foss/release/`

### Generating JSON-RPC Bindings

If you modify the core library and need to regenerate bindings:

```bash
# Generate schema
cd jni/deltachat-core-rust/deltachat-rpc-server
cargo run -- --openrpc > ../../../schema.json
cd ../../../

# Generate Java bindings (requires dcrpcgen tool)
dcrpcgen java --schema schema.json -o ./src/main/java/
```

---

## Code Architecture

### Separation of Concerns

The app follows a **UI/Model separation** architecture:

- **Model Layer**: Implemented in Rust (deltachat-core-rust)
  - Handles all business logic: messaging, encryption, database, networking
  - Provides high-level API to UI via JNI

- **UI Layer**: Implemented in Java (Android app)
  - Renders user interface
  - Handles user interactions
  - Calls core library for all data operations
  - No business logic should be in UI layer

### Package Organization

#### `org.thoughtcrime.securesms.*` - Main UI Package
Legacy namespace from Signal (original codebase this was based on). Contains all Android UI code:

- **Activities**: Top-level screens (e.g., `ConversationListActivity`, `ConversationActivity`)
- **Fragments**: Reusable UI components
- **Adapters**: RecyclerView/ListView adapters
- **ViewHolders**: Item view holders
- **Components**: Custom views and UI components

#### `com.b44t.messenger.*` - Core Integration Package
Java wrappers for the Rust core library:

- `DcContext.java` - Main context object (represents an account)
- `DcMsg.java` - Message object
- `DcChat.java` - Chat/conversation object
- `DcContact.java` - Contact object
- `DcChatlist.java` - List of chats
- `DcAccounts.java` - Multi-account manager
- `DcEvent.java` - Event system for core callbacks
- `DcJsonrpcInstance.java` - JSON-RPC communication

#### `chat.delta.rpc.*` - JSON-RPC Bindings (Generated)
Auto-generated code for JSON-RPC communication with core. Do not edit manually.

### Data Flow

```
User Interaction → Activity/Fragment → DcContext → Core Library (Rust)
                                                          ↓
                                                    Database/Network
                                                          ↓
DcEventEmitter ← DcEvent ← Core Library (async callback)
        ↓
UI Update (via observers/listeners)
```

---

## Development Workflows

### Starting Development

1. **Check out a feature branch**:
   ```bash
   git checkout -b username/feature-name
   ```

2. **Update core submodule** (if needed):
   ```bash
   ./scripts/update-core.sh                    # Shows current branch
   ./scripts/update-core.sh BRANCH_OR_TAG      # Update to specific version
   ./scripts/clean-core.sh                     # Clean core build (if issues)
   ./scripts/ndk-make.sh                       # Rebuild native library
   ```

3. **Make changes** following coding conventions

4. **Test changes**:
   ```bash
   ./gradlew test                              # Unit tests
   ./gradlew connectedAndroidTest              # Instrumented tests
   ```

5. **Build APK**:
   ```bash
   ./gradlew assembleDebug
   ```

6. **Create Pull Request**:
   - Add meaningful description
   - Include screenshots for UI changes (before/after)
   - Keep diff small (no refactoring in same PR as bug fixes)

### Git Workflow

#### Branch Naming
- For contributors with write access: `username/feature-name`
- For external contributors: Fork and create feature branch

#### Commit Messages
- Clear, descriptive messages
- Focus on "why" rather than "what"
- Follow existing commit message style in `git log`

#### Merging
- Default branch: `main`
- Rebase before merging if branches diverged: `git rebase main`
- Merge strategies:
  - **Squash merge** (default): For PRs with many small commits
  - **Rebase merge**: If all commits are meaningful and well-described

### Translation Workflow

- Translations managed via [Transifex](https://explore.transifex.com/delta-chat/)
- English source: `res/values/strings.xml`
- To push new strings:
  ```bash
  ./scripts/tx-push-source.sh
  ```
- To pull translations:
  ```bash
  ./scripts/tx-pull-translations.sh
  ```

**Important**: Don't mix string changes with refactoring to avoid forcing retranslation.

---

## Coding Conventions

### General Principles

1. **Embrace existing style**: Match the coding style of the file you're editing
2. **Minimize changes**: Don't refactor or rename in the same PR as bug fixes/features
3. **Readable over paradigmatic**: Favor readability over strict Java patterns
4. **Avoid premature optimization**: Keep things simple and on point
5. **No excessive abstraction**: Avoid unnecessary factories, one-liner functions, or abstraction layers
6. **Consistency matters**: Maintain consistency with existing code

### UX Philosophy

- **Work hard to avoid options and up-front choices** - Think about concrete user stories
- **Avoid speaking about keys/encryption in primary UI** - Keep it simple for users
- **Offline-first**: App must work offline and with poor network
- **Users don't read much**: Keep text minimal and clear
- **Highly useful features only**: Primary UI should show only widely useful features
- **Bury advanced features**: Put rarely-used features in menus

### Code Style

#### Naming Conventions
- Classes: `PascalCase`
- Methods/variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Resources: `snake_case`

#### Java Patterns
- **Avoid over-engineering**: Don't create helpers/utilities for one-time operations
- **Don't add unnecessary classes**: Classic Java loves factories and abstraction layers - resist this
- **Keep things direct**: Prefer direct implementation over excessive class hierarchies
- **No premature abstractions**: Three similar lines of code is better than premature abstraction

#### Comments
- Only add comments if they match existing file style
- Comment complex logic that isn't self-evident
- Don't add comments to code you didn't change
- Avoid stating the obvious

#### Error Handling
- Only add error handling for scenarios that can actually happen
- Trust internal code and framework guarantees
- Validate at system boundaries (user input, external APIs)
- Don't add fallbacks for impossible scenarios

### Core Integration Guidelines

- **Core provides UI-ready data**: The Rust core should serve data in a form that the UI doesn't need much additional work
- **If data transformation is needed**: Consider proposing a feature to core instead of implementing in UI
- **No business logic in UI**: All business logic belongs in core
- **UI only handles presentation**: Activities, fragments, and views should only handle display and user interaction

### Security Best Practices

- **Avoid OWASP Top 10 vulnerabilities**:
  - Command injection
  - SQL injection (use prepared statements)
  - XSS (sanitize HTML)
  - Path traversal
  - Insecure deserialization
- **Validate user input** at entry points
- **Use SafeContentResolver** for content URI access (prevents Surreptitious Sharing attack)
- **Don't commit secrets**: Avoid committing `.env`, `credentials.json`, API keys

---

## Testing

### Unit Tests

Located in `src/test/java/`

```bash
# Run all unit tests
./gradlew test

# Run tests for specific flavor
./gradlew testGplayDebugUnitTest
./gradlew testFossDebugUnitTest
```

### Instrumented Tests (UI Tests)

Located in `src/androidTest/java/com/b44t/messenger/`

#### Test Categories
- `uitests/online/` - Tests requiring network/email
- `uitests/offline/` - Offline UI tests
- `uibenchmarks/` - Performance benchmarks

#### Setup for UI Tests

1. **Disable animations** (required for Espresso):
   - Go to Developer Options
   - Set all of these to **0x**:
     - Window animation scale
     - Transition animation scale
     - Animator duration scale

2. **Configure test credentials** (for online tests):
   Add to `~/.gradle/gradle.properties`:
   ```properties
   TEST_ADDR=youraccount@yourdomain.org
   TEST_MAIL_PW=yourpassword
   ```

3. **Run tests**:
   ```bash
   # Command line
   ./gradlew connectedAndroidTest

   # Android Studio
   # Run → Edit Configurations → + → Android Instrumented Test
   # Select "All in Module" or specific test class
   ```

#### Benchmarks

Run benchmarks to measure performance:

```bash
./gradlew connectedAndroidTest
```

Results appear in logcat like:
```
MEASURED RESULTS (Benchmark) - Going through all 10 chats: 11635,11207,11363,...
```

Paste results into LibreOffice Calc, use "Data / Text to columns" with `,` separator to analyze.

### Testing Best Practices

- Test on both gplay and foss flavors when making flavor-specific changes
- Test on multiple Android versions (at least min and target SDK)
- Test on both ARM and x86 architectures if changing native code
- Include before/after screenshots in PRs for UI changes

---

## Release Process

Detailed in [RELEASE.md](./RELEASE.md). Summary:

### Version Bump

1. Update core library:
   ```bash
   ./scripts/update-core.sh TAG
   ./scripts/ndk-make.sh
   ```

2. Update translations:
   ```bash
   ./scripts/tx-pull-translations.sh
   ./scripts/create-local-help.sh
   ```

3. Update `CHANGELOG.md` with version and date

4. Bump `versionCode` and `versionName` in `build.gradle`

### Build Release APKs

```bash
# In Android Studio
# Build → Generate Signed Bundle or APK
# Select "APK", add keys, flavor "gplayRelease"
```

### Distribution Channels

1. **Beta testing**: Upload to testrun.org
2. **GitHub Releases**: Tag version with `v` prefix (e.g., `v2.25.0`)
3. **Play Store**: Upload via Play Console, rollout 50% → 99% → 100%
4. **F-Droid**: Automatically builds from git tags starting with `v`
5. **Huawei AppGallery**: Manual upload

---

## Common Development Tasks

### Adding a New Feature

1. **Consider UX philosophy** (minimal options, offline-first, simplicity)
2. **Check if core changes needed** before implementing in UI
3. **Create feature branch**: `username/feature-name`
4. **Implement changes**:
   - Match existing code style
   - Keep changes focused
   - No refactoring in same PR
5. **Add tests** for new functionality
6. **Update documentation** if needed
7. **Create PR** with description and screenshots

### Modifying Core Integration

1. Update core submodule:
   ```bash
   ./scripts/update-core.sh BRANCH_OR_TAG
   ```

2. Rebuild native library:
   ```bash
   ./scripts/ndk-make.sh
   ```

3. Regenerate JSON-RPC bindings if core API changed:
   ```bash
   cd jni/deltachat-core-rust/deltachat-rpc-server
   cargo run -- --openrpc > ../../../schema.json
   cd ../../../
   dcrpcgen java --schema schema.json -o ./src/main/java/
   ```

4. Update Java wrappers (`com.b44t.messenger.*`) if needed

### Adding a New String Resource

1. Edit `res/values/strings.xml`:
   ```xml
   <string name="my_new_string">My text here</string>
   ```

2. Push to Transifex for translation (if releasing soon):
   ```bash
   ./scripts/tx-push-source.sh
   ```

3. Use in code:
   ```java
   String text = getString(R.string.my_new_string);
   ```

### Debugging Native Code

If you encounter native crashes:

1. **Get crash log** from Logcat or crash report

2. **Decode symbols**:
   ```bash
   $ANDROID_NDK_ROOT/ndk-stack --sym obj/local/armeabi-v7a --dump crash.txt > decoded.txt
   ```

   Replace `armeabi-v7a` with the correct architecture from the crash.

3. **Analyze stack trace** in `decoded.txt`

### Working with Build Flavors

To build for a specific flavor:

```bash
# Gplay (Google Play)
./gradlew assembleGplayDebug
./gradlew assembleGplayRelease

# FOSS (F-Droid)
./gradlew assembleFossDebug
./gradlew assembleFossRelease
```

To build for a specific architecture:

```bash
# Set ABI_FILTER in gradle.properties or via command line
./gradlew assembleDebug -PABI_FILTER=arm64-v8a
```

### Adding a New Dependency

1. Add to `build.gradle`:
   ```gradle
   dependencies {
       implementation 'group:artifact:version'
   }
   ```

2. For flavor-specific dependencies:
   ```gradle
   gplayImplementation 'com.google.firebase:firebase-messaging:24.1.2'
   fossImplementation 'some.foss:alternative:1.0.0'
   ```

3. Sync project:
   ```bash
   ./gradlew --refresh-dependencies
   ```

4. Update ProGuard rules if needed in `proguard-rules.pro`

---

## WebXDC Support

ArcaneChat has **extended WebXDC support** beyond standard Delta Chat:

### Standard WebXDC Features
- `window.webxdc` API for app communication
- `sendUpdate()` and `setUpdateListener()` for state synchronization
- Sandboxed execution environment

### ArcaneChat-Specific Extensions

#### 1. Version Detection
```javascript
// Detect ArcaneChat and its version
if (window.webxdc.arcanechat) {
    console.log("Running in ArcaneChat:", window.webxdc.arcanechat);
}
```

#### 2. Enhanced `sendToChat()`

**Subject Support**:
```javascript
window.webxdc.sendToChat({
    text: "Check this out!",
    subject: "My Custom Subject"  // ArcaneChat extension
});
```

**HTML Support**:
```javascript
window.webxdc.sendToChat({
    text: "Plain text fallback",
    html: "<b>Rich HTML content</b> with <i>formatting</i>"  // ArcaneChat extension
});
```

**File Type Hints**:
```javascript
window.webxdc.sendToChat({
    file: myFileBlob,
    type: "sticker"  // Options: "sticker", "image", "audio", "video", "file"
});
```

#### 3. External Links
- WebXDC apps can include external links
- Links open in user's browser
- Useful for donation pages, documentation, etc.

#### 4. Orientation Control
In `manifest.toml`:
```toml
orientation = "landscape"  # Force landscape mode
```

### Testing WebXDC Apps

1. Build a `.xdc` file (zip with index.html and manifest.toml)
2. Send to yourself in ArcaneChat
3. Open the app from the message
4. Test ArcaneChat-specific features

---

## Important Patterns

### Event System

Core library sends events via `DcEventEmitter`:

```java
// Subscribe to events
DcContext dcContext = ...;
dcContext.eventEmitter.addListener(new DcEventEmitter.DcEventDelegate() {
    @Override
    public void handleEvent(int accountId, DcEvent event) {
        if (event.getId() == DcContext.DC_EVENT_INCOMING_MSG) {
            int msgId = event.getData1Int();
            // Handle new message
        }
    }
});
```

Common events:
- `DC_EVENT_INCOMING_MSG` - New message received
- `DC_EVENT_MSGS_CHANGED` - Message list changed
- `DC_EVENT_CHAT_MODIFIED` - Chat properties changed
- `DC_EVENT_CONTACTS_CHANGED` - Contact list changed

### Activity Lifecycle with Core

```java
public class MyActivity extends AppCompatActivity {
    private DcContext dcContext;
    private int chatId;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        dcContext = DcHelper.getContext(this);  // Get current account context
        chatId = getIntent().getIntExtra(CHAT_ID_EXTRA, 0);
    }

    @Override
    protected void onResume() {
        super.onResume();
        dcContext.eventEmitter.addListener(eventListener);
    }

    @Override
    protected void onPause() {
        super.onPause();
        dcContext.eventEmitter.removeListener(eventListener);
    }
}
```

### Background Work

Use Android WorkManager for background tasks:

```java
// Schedule work
WorkManager.getInstance(context)
    .enqueue(new OneTimeWorkRequest.Builder(MyWorker.class).build());
```

Core library handles its own background work (networking, encryption), so avoid implementing duplicate logic.

### Multi-Account Support

```java
// Get account manager
DcAccounts accounts = DcAccounts.getInstance(context);

// Get number of accounts
int count = accounts.getCount();

// Switch account
accounts.selectAccount(accountId);

// Get context for specific account
DcContext dcContext = accounts.getAccount(accountId);
```

### Resource Management

Always close core objects when done:

```java
DcMsg msg = dcContext.getMsg(msgId);
try {
    // Use msg
} finally {
    msg.release();  // Free native memory
}
```

Or use try-with-resources if the class implements `AutoCloseable`.

---

## Troubleshooting

### Build Issues

#### "SDK directory does not exist"

**Problem**: `local.properties` points to wrong SDK path.

**Solution**: Remove `local.properties` or fix the `sdk.dir` path:
```properties
sdk.dir=/path/to/Android/Sdk
```

#### "NDK not found"

**Problem**: NDK not installed or `ANDROID_NDK_ROOT` not set.

**Solution**:
1. Install NDK 27.0.12077973 via Android Studio SDK Manager
2. Set environment variable:
   ```bash
   export ANDROID_NDK_ROOT=${HOME}/Android/Sdk/ndk/27.0.12077973
   ```

#### Native library build fails

**Problem**: Rust toolchains not installed or core submodule not initialized.

**Solution**:
```bash
# Initialize submodules
git submodule update --init --recursive

# Install Rust toolchains
./scripts/install-toolchains.sh

# Clean and rebuild
./scripts/clean-core.sh
./scripts/ndk-make.sh
```

#### ProGuard errors in release build

**Problem**: ProGuard rules missing for a library.

**Solution**: Add keep rules in `proguard-rules.pro`:
```proguard
-keep class com.example.library.** { *; }
```

### Runtime Issues

#### App crashes on startup

**Checklist**:
1. Native libraries built? Check `libs/` directory for `.so` files
2. All architectures built? Check for `armeabi-v7a`, `arm64-v8a`, `x86`, `x86_64`
3. Check Logcat for stack trace
4. Decode native crash with `ndk-stack` if needed

#### Events not received

**Problem**: Event listener not registered or removed too early.

**Solution**:
- Register listener in `onResume()`
- Remove listener in `onPause()`
- Keep reference to listener (don't use anonymous class)

#### Database locked errors

**Problem**: Multiple threads accessing database simultaneously.

**Solution**: Core library handles database access. Don't access database directly. Use core API methods.

### Testing Issues

#### UI tests fail

**Problem**: Animations not disabled.

**Solution**: In Developer Options, set these to **0x**:
- Window animation scale
- Transition animation scale
- Animator duration scale

#### Online tests fail

**Problem**: Test credentials not configured.

**Solution**: Add to `~/.gradle/gradle.properties`:
```properties
TEST_ADDR=youraccount@yourdomain.org
TEST_MAIL_PW=yourpassword
```

### Docker/Podman Issues

#### "storage driver must be set"

**Problem**: Podman storage not configured.

**Solution**: In `/etc/containers/storage.conf`, set:
```conf
driver = "overlay"
```

---

## Additional Resources

### Documentation Files
- **BUILDING.md**: Complete build setup guide
- **CONTRIBUTING.md**: Contribution guidelines
- **RELEASE.md**: Release process checklist
- **docs/f-droid.md**: F-Droid release process
- **docs/playstore.md**: Play Store release process

### External Links
- **Delta Chat Core**: https://github.com/deltachat/deltachat-core-rust
- **Delta Chat Android**: https://github.com/deltachat/deltachat-android
- **WebXDC Specification**: https://webxdc.org/
- **Community Forum**: https://support.delta.chat/
- **Delta Chat Standards**: https://github.com/deltachat/deltachat-core-rust/blob/master/standards.md

### Communication Channels
- GitHub Issues: Bug reports and feature requests
- Delta Chat Forum: Feature discussions and support
- Testing Channels: For beta testers (mentioned in RELEASE.md)

---

## Quick Reference

### Essential Commands

```bash
# Build commands
./gradlew assembleDebug              # Build debug APK
./gradlew assembleRelease            # Build release APK
./gradlew assembleGplayDebug         # Build gplay debug
./gradlew assembleFossDebug          # Build FOSS debug

# Testing
./gradlew test                       # Unit tests
./gradlew connectedAndroidTest       # Instrumented tests

# Native library
./scripts/ndk-make.sh                # Build native library
./scripts/clean-core.sh              # Clean core build
./scripts/update-core.sh TAG         # Update core to version

# Translations
./scripts/tx-pull-translations.sh    # Pull translations
./scripts/tx-push-source.sh          # Push source strings

# Install toolchains
./scripts/install-toolchains.sh      # Install Rust toolchains
```

### Key Directories

```
src/main/java/org/thoughtcrime/securesms/  - Main UI code
src/main/java/com/b44t/messenger/          - Core integration
src/main/res/                               - Android resources
jni/deltachat-core-rust/                   - Core library (submodule)
libs/                                       - Native libraries (.so)
build/outputs/apk/                         - Built APKs
```

### Configuration Files

```
~/.gradle/gradle.properties          - Signing keys, test credentials
build.gradle                         - Main build config
proguard-rules.pro                  - ProGuard rules
google-services.json                - Firebase config (gplay)
```

---

## Version Information

This CLAUDE.md was generated for:
- **ArcaneChat Version**: 2.25.0
- **Build Tools**: Android Gradle Plugin 8.11.1
- **NDK Version**: 27.0.12077973
- **Min SDK**: 21
- **Target SDK**: 35

Last updated: 2025-11-24
