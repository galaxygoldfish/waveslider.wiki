<img src="https://github.com/galaxygoldfish/waveslider/assets/77251765/8272f0f1-3fec-4565-b108-157e9ac11b61" width="100%" />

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


### Customizing animation

By default, the wave animates indefinitely and flattens when the user adjusts the slider, however this behavior is customizable with the [WaveAnimationOptions](https://github.com/galaxygoldfish/waveslider/blob/main/waveslider/src/main/java/com/galaxygoldfish/waveslider/WaveAnimationOptions.kt) class. To use it, supply the ```animationOptions``` parameter.

```kotlin
 WaveSlider(
     ..
     animationOptions = WaveSliderDefaults.animationOptions(
          animateWave = true, // Whether to animate the wave
          reverseDirection = false, // When true, the wave's direction will be to the left
          flatlineOnDrag = true, // Whether to flatten the wave when dragging the slider
          reverseFlatline = false // When true, the slider will be flat by default and wavy when dragg# ing
     )
)
```

To experiment with the different animation options, [download the demo application](https://github.com/galaxygoldfish/waveslider/releases)

<img src="https://github.com/galaxygoldfish/waveslider/assets/77251765/5ffc2198-b609-4648-93ff-e599c51ffb3f" align="right" />

### Blocking user input

```WaveSlider``` supports the enabled/disabled state with identical behavior to the Material ```Slider``` component. When the slider is disabled, it will not respond to user input, the animation will stop and separate disabled state colors will be used. 

```kotlin
WaveSlider(
    ..
    enabled = false
)
```

### Customizing colors

The ```WaveSlider``` allows customization of colors similar to the Material ```Slider``` composable, however it uses a separate [WaveSliderColors](https://github.com/galaxygoldfish/waveslider/blob/main/waveslider/src/main/java/com/galaxygoldfish/waveslider/WaveSliderColors.kt) class. To use it, you can create an instance using the ```WaveSliderDefaults.colors()``` method:

```kotlin
WaveSlider(
     ..
     colors = WaveSliderDefaults.colors(
          thumbColor = MaterialTheme.colorScheme.primary,
          activeTrackColor = MaterialTheme.colorScheme.primaryContainer 
          ..
     )
)
``` 
![WaveSliderColorDiagram](https://github.com/galaxygoldfish/waveslider/assets/77251765/bb7489db-c591-4b9a-96cd-86eb0ba026f1)

### Customizing the thumb

The WaveSlider library offers 4 pre-made thumb components that you can use, or you can create your own custom thumb if needed. If you are creating your own thumb, you can use ```LocalThumbColor.current``` as the main color to match the rest of the slider colors. To test out the included thumb components, check out the [demo app](https://github.com/galaxygoldfish/waveslider/releases)

Using a built-in thumb:
```kotlin
WaveSlider(
    ..
    thumb = {
        DiamondThumb()
    }
)
```

Using a custom thumb:
```kotlin
WaveSlider(
   ..
   thumb = {
       Box(
           modifier = Modifier.clip(RoundedCornerShape(35.dp)
                          .background(LocalThumbColor.current) // Use this to match the slider colors
       ) { .. }
   }
)
```

![WaveSliderThumbOptions](https://github.com/galaxygoldfish/waveslider/assets/77251765/e76c5aa2-0d42-4946-9a02-0873a3c7774d)

### Customizing the wave

Additionally, if you would like to fine tune the amplitude and frequency of the wave, you may supply them as float values to the composable. Keep in mind that it is a sine wave and the default amplitude is 15F and frequency is 0.07F

```kotlin
WavySlider(
    ..
    waveOptions = WaveSliderDefaults.waveOptions(
        frequency = 0.05F,
        amplitude = 20F
    )
)
```

### Adding steps

Behaving like the Material ```Slider``` component, WaveSlider supports it in the same manner

```kotlin
WaveSlider(
    ..
    steps = 5
```

### Contributing

If you run into any bug or unwanted behavior, or have a feature to add, please open an issue or pull request 👨🏻‍💻