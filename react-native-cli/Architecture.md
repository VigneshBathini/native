React Native Architecture
Three important concepts:
1. JS Thread – Executes JavaScript logic, React components and event handlers.
2. UI Thread – Handles native UI operations, layout and drawing.
3. Shadow Thread – Calculates layout using Yoga.

React Native New Architecture
Three important components:

1. JSI (JavaScript Interface)
- Enables direct communication between JavaScript and native C++ objects.
- Removes dependency on the old asynchronous Bridge for native module communication.
2. Fabric
- New rendering system.
- Handles native UI rendering and supports modern React features.
3. TurboModules
- New native module system.
- Supports lazy loading of native modules.
Easy way to remember:
Component	Responsibility
JSI	JS–Native communication
Fabric	UI rendering
TurboModules	Native modules