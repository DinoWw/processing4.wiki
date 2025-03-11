[TBD]

Processing 4.4.0 focuses on modernizing the project's infrastructure to support future development. The key updates include migrating the build system from Ant to Gradle and beginning the transition from Swing to Jetpack Compose Multiplatform. Additionally, this release introduces various quality-of-life improvements for developers working on the codebase. With these changes, we hope to lower the barrier for contributing to the project.

# About the Processing 4.4.0 Release

See: https://github.com/processing/processing4/pull/888

# What's New in Processing 4.4.0?

* New Gradle build system to the Processing IDE.
* Installers for macOS (dmg), Widows (msi), linux (deb)
* Windows: Start menu item
* Jetpack Compose
* Kotlin Support for the IDE
* Splash screen Refactor + Animation
* New `pde://` schema and functionality
* ...

# Known Issues 

* File and folder icons are missing in the Examples window [#956](https://github.com/processing/processing4/issues/956)
* The title is not legible when the window is out of focus on macOS
* It’s unclear where to click and drag the window
* On Windows, when changing theme, the title bar color doesn't update until restart
* ...
