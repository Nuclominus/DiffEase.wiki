Welcome to the official wiki for the **DiffEase** library! **DiffEase** is a library for creating progressive recycler view adapters without using `notifyDataSetChanged` and based on DiffUtils. This wiki serves as a comprehensive guide to help you get started with using **DiffEase** in your Android projects.

## Getting Started

### Installation
To use DiffEase in your project, you need to add the following dependency:


Gradle Groovy DSL:

```groovy
implementation 'io.github.nuclominus:diffease:$diffeaseVersion'
```

Gradle Kotlin DSL:

```kotlin
implementation("io.github.nuclominus:diffease:$diffeaseVersion")
```

Version catalog:
```yml
[versions]
...
diffease = <diffeaseVersion>

[libraries]
...
diffease = { group = "io.github.nuclominus", name = "diffease", version.ref = "diffease" }
```

# Usage

### 1. [Basic usage. Simple Adapter](https://github.com/Nuclominus/DiffEase/wiki/1.-Basic-Usage.-Simple-Adapter)
### 2. [Advanced usage. MultiType adapter](https://github.com/Nuclominus/DiffEase/wiki/2.-Advanced-usage.-MultiType-adapter)

## Contributing

We welcome contributions to the **DiffEase** library! If you have any ideas for improvements or bug fixes, feel free to open an issue or submit a pull request on GitHub.