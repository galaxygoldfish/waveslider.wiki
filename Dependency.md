### Adding the dependency

Before using this library, you must add it as a dependency to your project


1. Make sure you have JitPack added as a repository in your root-level build.gradle file
```gradle
allprojects {
    repositories {
        ..
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add the dependency in your ```:app``` level build.gradle
```gradle
dependencies {
      ..
      implementation 'com.github.galaxygoldfish:waveslider:VERSION'
 }
```
