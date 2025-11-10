# Rubik's Cube Unity Project - Systems Documentation

## Project Overview
This Unity project implements a fully functional 3D Rubik's Cube game with support for various cube sizes (2x2 to 6x6), multiple input methods, save/load functionality, and a complete UI system. The project is built with .NET Framework 4.7.1 and uses a modular architecture with scriptable objects and event-driven design.

## Core Architecture

### 1. Game Management System

#### GameManager (Singleton)
**Location:** `Assets\Scripts\Managers\GameManager.cs`
- **Primary Responsibilities:**
  - Application lifecycle management
  - Scene loading and unloading (Main Menu ↔ Game Scene)
  - Save/Load game state functionality
  - Player data persistence
  - Cube size configuration

- **Key Features:**
  - Persistent data storage in `Application.persistentDataPath + "/Saves/"`
  - JSON-based save system for player progress
  - Scene management with additive loading
  - Cube size validation (2-6 cubes)

#### GlobalGameStateManager
**Location:** `Assets\Scripts\Managers\GlobalGameStateManager.cs`
- **Game States:**
  - `MainMenu`: Initial menu state
  - `GameSetup`: Cube generation and scrambling phase
  - `InGame`: Active gameplay
  - `PauseMenu`: Game paused
  - `Win`: Victory condition met

### 2. Cube Generation & Management System

#### RubikGenerator (Singleton)
**Location:** `Assets\Scripts\Generators\RubikGenerator.cs`
- **Core Functions:**
  - Dynamic cube generation (2x2 to 6x6 sizes)
  - 3D positioning calculation with proper spacing
  - Tile generation for each face of individual cubes
  - Slice management for rotations

- **Technical Details:**
  - Uses 3D array structure: `cubes[x][y][z]` and `cubesPositions[x][y][z]`
  - Supports configurable spacing and tile padding
  - Face markers for cube identification (Front, Back, Left, Right, Up, Down)

#### RubikCubeManager (Singleton)
**Location:** `Assets\Scripts\Managers\RubikCubeManager.cs`
- **Primary Responsibilities:**
  - Cube solving state detection
  - Face color management and rotation logic
  - Win condition checking
  - Color persistence and restoration

- **Key Algorithms:**
  - `GetFaceTiles()`: Complex face identification based on rotation axis
  - `RotateSide()`: 90-degree color rotation algorithm
  - `IsSolved()`: Comprehensive solving verification
  - Bubble sort implementation for tile ordering (marked for optimization)

### 3. Rotation & Control System

#### RubikController
**Location:** `Assets\Scripts\Controllers\RubikController.cs`
- **Features:**
  - Manual and automatic rotation commands
  - Undo system with command stack
  - Auto-solve functionality
  - Scrambling algorithm
  - Win animation system

- **Command System:**
  ```csharp
  public struct RotationCommand {
      public CommandType commandType;
      public int xIndex, yIndex, zIndex;
      public AXIS axis;
      public float direction, angle;
  }
  ```

#### RubikRotator (Singleton)
**Location:** `Assets\Scripts\Controllers\RubikRotator.cs`
- **Core Functions:**
  - Physical cube reset to original positions
  - Complex tile color rotation logic for all 6 faces
  - Handles clockwise/counter-clockwise rotations per axis
  - Coordinate system management

### 4. Input System

#### RubikInput (Base Input Manager)
**Location:** `Assets\Scripts\Input\RubikInput.cs`
- **Multi-Platform Support:**
  - Platform detection (Android vs PC)
  - Dynamic input component switching
  - Camera control and cube rotation detection

- **Input Modes:**
  - `cubeRotationMode`: Slice rotation input
  - `cameraOrbitMode`: Camera orbit controls
  - Zoom functionality with portrait/landscape adaptation

#### Platform-Specific Input
- **RubikPCInput**: Mouse and keyboard controls
- **RubikTouchInput**: Touch gestures for mobile devices

### 5. Data Persistence System

#### PlayerData (ScriptableObject)
**Location:** `Assets\Scripts\Scriptables\PlayerData.cs`
- **Stored Data:**
  - Game timing (`LevelTime` struct with hours:minutes:seconds)
  - Cube size preferences
  - Current cube state (colors and positions for all faces)
  - High scores and session data

#### RubikCubePreset (ScriptableObject)
**Location:** `Assets\Scripts\Scriptables\RubikCubePreset.cs`
- **Configuration:**
  - Default colors for each face
  - Face identification system
  - Color schemes and visual settings

### 6. Event System (KAI Event System)

#### Custom Event Architecture
**Location:** `Assets\Kai Event System\Scripts\`
- **Components:**
  - `GameEvent`: Basic event broadcasting
  - `GameEventCollection`: Grouped event execution
  - `GameEventListener`: Event response handling
  - `CustomEvent`: Base event class with listener management

- **Event Types:**
  - Application start events
  - Game state transitions
  - Win condition triggers
  - Scramble completion notifications

### 7. User Interface System

#### InGameUIManager
**Location:** `Assets\Scripts\UI\InGameUIManager.cs`
- **UI Elements:**
  - Real-time timer display
  - Undo/Solve/Pause button management
  - Confirmation dialogs
  - Victory screen with completion time

#### MainMenuUIManager
**Location:** `Assets\Scripts\UI\MainMenuUIManager.cs`
- **Menu Features:**
  - New game creation
  - Continue game option
  - Cube size selection
  - Settings management

### 8. Face Marking System

#### Face Marker Components
**Location:** `Assets\Scripts\Markers\`
- **Marker Types:**
  - `MarkAsFrontFace`, `MarkAsBackFace`
  - `MarkAsLeftFace`, `MarkAsRightFace`
  - `MarkAsUpFace`, `MarkAsDownFace`
  - `MarkAsCameraPivot`

- **Purpose:**
  - Runtime face identification during rotations
  - Color management and state tracking
  - Rotation logic determination

## Technical Specifications

### Performance Considerations
- **Known Optimization Opportunities:**
  - Bubble sort algorithm in `RubikCubeManager.GetFaceTiles()` (O(n²) complexity)
  - Face tile identification could be cached
  - Color rotation calculations could be optimized

### Save System Architecture
- **File Location:** `Application.persistentDataPath + "/Saves/player.json"`
- **Format:** JSON serialization using Unity's JsonUtility
- **Data Persistence:** Automatic save on application quit and state changes

### Scalability Features
- **Cube Size Support:** 2x2, 3x3, 4x4, 5x5, 6x6 cubes
- **Dynamic Generation:** Runtime cube creation without pre-built assets
- **Multi-Platform:** Android and PC input support

### Code Quality Notes
- **Singleton Pattern:** Used extensively for manager classes
- **Event-Driven Architecture:** Decoupled systems using custom event system
- **ScriptableObject Usage:** Configuration and data persistence
- **Modular Design:** Separated concerns with clear responsibilities

## Dependencies
- **Unity Engine**: Core game engine
- **KAI Event System**: Custom event management framework
- **UnityEngine.UI**: UI system components
- **System.Collections**: Data structures
- **System.IO**: File operations for save/load

## Project Structure
```
Assets/
├── Scripts/
│   ├── Controllers/          # Game logic controllers
│   ├── Generators/           # Cube generation system
│   ├── Input/               # Platform-specific input handlers
│   ├── Managers/            # Core game managers
│   ├── Markers/             # Face identification components
│   ├── Scriptables/         # Data containers and configurations
│   └── UI/                  # User interface managers
├── Kai Event System/        # Custom event framework
│   ├── Scripts/             # Event system core
│   ├── Example/             # Example implementations
│   └── Editor/              # Editor tools for event management
└── Assembly-CSharp.csproj   # Main project assembly
```

## Future Enhancement Opportunities

### Performance Optimizations
1. Replace bubble sort with more efficient sorting algorithms
2. Implement object pooling for cube generation
3. Cache face tile relationships
4. Optimize color rotation calculations

### Feature Expansions
1. Additional cube algorithms and solving methods
2. Multiplayer functionality
3. Achievement system
4. Custom color themes
5. Animation improvements
6. Sound effects integration

### Architecture Improvements
1. Further modularization of systems
2. Enhanced error handling
3. Unit testing framework
4. Performance profiling integration
5. Memory usage optimization

This documentation provides a comprehensive overview of the current Rubik's Cube project systems. The architecture demonstrates good separation of concerns with room for optimization and expansion.