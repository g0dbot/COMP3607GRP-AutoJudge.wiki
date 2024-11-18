This page will explore the Design Patterns used in this project, how the applications conform to SOLID principles, and the class diagram illustrating the overview of our AutoJudge Application.

_1. Singleton Pattern (for Style class)_
The Style class retrieves configuration values using a centralized static method (getConfigValue). This implies that configuration management relies on a single, shared instance of the configuration data.
Purpose: Ensures a single source of truth for configuration data across the application.

_2. Factory Method Pattern (implied in StyleKey.valueOf)_
The valueOf method in the StyleKey enum converts a string to its corresponding enum instance. While this is part of the Enum implementation, it resembles a factory method that dynamically creates the appropriate key based on input.
Purpose: Encapsulates the creation logic of StyleKey objects.

_3. Builder Pattern (for SplashScreen UI)_
The SplashScreen constructor systematically builds a GUI by combining components like the progress bar, filler panel, and logo.
Purpose: Incrementally constructs a complex object (the splash screen) by setting various properties and adding components.

_4. Strategy Pattern (Config Abstraction)_
The Config interface provides a blueprint for different types of configuration implementations, such as Style. This allows the behavior of the configuration system to change based on the specific class used.
Purpose: Enables different strategies for managing configurations (e.g., styles, themes).

_5. Decorator Pattern (Swing Components Styling)_
The SplashScreen class customizes JProgressBar, JPanel, and other Swing components by decorating them with specific styles like colors, borders, and dimensions.
Purpose: Dynamically adds behaviors or appearances to components without altering their structure.

_6. Facade Pattern (for Config Usage in UI)_
The Style.getConfigValue method acts as a facade for accessing configuration data. The UI classes (like SplashScreen) interact with Style to get configuration values, hiding the underlying complexity of loading or managing configurations.
Purpose: Simplifies the interface for accessing configuration values.

**## Improvements for Better Design**

_-Encapsulate Config Initialization:_ Move the configuration loading (loadConfig) into a proper lifecycle method or initialization block in Style.

_-Reduce Static Dependency:_ Use dependency injection for the Config interface to avoid static access and improve testability.

_-Enforce Separation of Concerns:_ Ensure Style is strictly for configurations and not UI-related logic.

These patterns collectively ensure modularity, scalability, and reusability in the design.