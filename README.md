# Xposed API Stub

Minimal Xposed Framework API stub for compiling LSPosed/Xposed modules.

## Usage

### Gradle (JitPack)
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.barbarkaragul-oss:xposed-api-stub:v82'
}
```

### Local
```gradle
compileOnly files('libs/api-82.jar')
```

## Included Classes
- `de.robv.android.xposed.IXposedHookLoadPackage`
- `de.robv.android.xposed.IXposedHookZygoteInit`
- `de.robv.android.xposed.XposedBridge`
- `de.robv.android.xposed.XposedHelpers`
- `de.robv.android.xposed.XC_MethodHook`
- `de.robv.android.xposed.XC_MethodReplacement`
- `de.robv.android.xposed.XSharedPreferences`
- `de.robv.android.xposed.callbacks.XC_LoadPackage`
