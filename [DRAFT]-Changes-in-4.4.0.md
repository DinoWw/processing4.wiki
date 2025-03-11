[TBD]

Processing 4.4.0 focuses on modernizing the project's infrastructure to support future development. The key updates include migrating the build system from Ant to Gradle and beginning the transition from Swing to Jetpack Compose Multiplatform. Additionally, this release introduces various quality-of-life improvements for developers working on the codebase. With these changes, we hope to lower the barrier for contributing to the project.


# About the Processing 4.4.0 Release

See: https://github.com/processing/processing4/pull/888

# What's New in Processing 4.4.0?

* New Gradle build system to the Processing IDE.
* Installers for macOS (dmg), Widows (msi), linux (snap)
* Windows: Start menu item
* Jetpack Compose
* Kotlin Support for the IDE
* Splash screen Refactor + Animation
* New `pde://` schema and functionality
* ...

# Known Issues

Nobody's perfect, and that goes for this release too. We've done our best to spot and address any regressions and new bugs, but there are still a few that couldn't be addressed in time for this release. Here are some issues we're aware of in 4.4.0.

* File and folder icons are missing in the Examples window [#956](https://github.com/processing/processing4/issues/956)
* The title is not legible when the window is out of focus on macOS
* On Windows, when changing theme, the title bar color doesn't update until restart
* It’s unclear where to click and drag the window
* JavaFX throws an error on macOS (arm)
* ...

# Build it Yourself

Clone the repository and open it in IntelliJ. Building Processing now takes only one click :)

![Building Processing Locally with Gradle in IntelliJ](https://github.com/user-attachments/assets/3165cf8d-c449-4383-8833-5cadfffeb94e)
