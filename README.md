# jeremy-linux

If you move your Expo project to a Linux PC, you can set it up and build an APK locally (or still use EAS) like this:

1. **Clone the repo:**

```bash
git clone <your-repo-url>
cd fast_food
```

2. **Install dependencies:**

```bash
npm install
```

or

```bash
yarn install
```

3. **Install Expo CLI (local):**

```bash
npm install --global expo-cli
```

> Or just use `npx expo` for local CLI commands.

4. **Start the dev server (optional for testing):**

```bash
expo start
```

Then you can preview on a device using **Expo Go**.

5. **Configure EAS Build for Linux:**

```bash
eas build:configure
```

* Choose **Android** when prompted.
* This will create or update `eas.json`.

6. **Build APK locally on Linux (works on Linux only):**

```bash
eas build -p android --profile development --local
```

* Linux lets you build locally because Gradle/Android SDK work on Linux.
* This produces a local APK without relying on EAS servers.

7. **If you still use cloud EAS:**

```bash
eas build -p android --profile development
```

* Works from Linux too, and you can download the APK once the build completes.

**Tip:** Make sure Android SDK and `JAVA_HOME` are properly installed on Linux for local builds.

If you want, I can write a **ready-to-run step-by-step Linux setup** specifically for your `fast_food` Expo project that produces an APK. Do you want me to do that?
