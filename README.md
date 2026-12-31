# Easing Curves for Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE.md"><img src="https://img.shields.io/github/license/ardakazanci/EasingCompose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

Motion curves for Jetpack Compose, without the mystery.

[Türkçe](README.tr.md) | [English](README.en.md)

Easing is an early-stage animation library and demo playground for mobile interfaces.
It helps developers explore, preview, and reuse easing curves with a clean Kotlin core and a focused Compose adapter.

## Preview

<img src="docs/media/easing.webp" width="720" alt="Demo app previewing an easing curve">

[Watch the demo video](docs/media/easing.mp4)

## Quick Start

```kotlin
val value by animateFloatAsState(
    targetValue = if (expanded) 1f else 0f,
    animationSpec = tween(
        durationMillis = 700,
        easing = ComposeEasings.EaseOutExpo
    ),
    label = "easeOutExpo"
)
```

## License

Licensed under the Apache License, Version 2.0.
See [LICENSE.md](LICENSE.md).
