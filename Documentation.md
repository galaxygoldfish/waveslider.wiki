<img src="https://github.com/galaxygoldfish/waveslider/assets/77251765/e10848c0-3042-413c-add5-1f3f4e6d0540" width="100%" />

### Adding the dependency

Before using this library, you must first add it as a dependency to your project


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

### Using the composable

The main component of the library is the ```WaveSlider()``` composable, which can be used in any ```@Composable``` function context. Here is an example of the most basic use case:


<img src="https://github.com/galaxygoldfish/waveslider/assets/77251765/8c90cb1c-8a43-43b5-b8ce-a254a3456e59" align="right" />


```kotlin
 var sliderValue by remember { mutableStateOf(0.4F) }

 WaveSlider(
     value = sliderValue,
     onValueChange = { sliderValue = it }
)
```
