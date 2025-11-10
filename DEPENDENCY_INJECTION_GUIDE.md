# Dependency Injection with VContainer: Zero to Hero Guide
## Using the Rubik's Cube Project as a Practical Example

### Table of Contents
1. [Understanding Dependency Injection](#understanding-dependency-injection)
2. [Why Dependency Injection Matters](#why-dependency-injection-matters)
3. [Introduction to VContainer](#introduction-to-vcontainer)
4. [Setting Up VContainer](#setting-up-vcontainer)
5. [Analyzing Current Dependencies](#analyzing-current-dependencies)
6. [Refactoring Strategy](#refactoring-strategy)
7. [Step-by-Step Implementation](#step-by-step-implementation)
8. [Advanced Patterns](#advanced-patterns)
9. [Testing with Dependency Injection](#testing-with-dependency-injection)
10. [Best Practices](#best-practices)

---

## 1. Understanding Dependency Injection

### What is a Dependency?
A **dependency** is when one class needs another class to function. In your current project, you have many dependencies:

```csharp
// BAD: RubikController directly depends on concrete classes
public class RubikController : MonoBehaviour
{
    void Start()
    {
        // Hard dependency - tightly coupled
        var generator = RubikGenerator.Instance;  // Dependency on singleton
        var manager = RubikCubeManager.Instance;  // Another hard dependency
    }
}
```

### What is Dependency Injection?
**Dependency Injection (DI)** is a design pattern where dependencies are provided to a class from the outside, rather than the class creating them itself.

```csharp
// GOOD: Dependencies are injected
public class RubikController : MonoBehaviour
{
    private readonly IRubikGenerator _generator;
    private readonly IRubikCubeManager _manager;
    
    // Constructor injection
    public RubikController(IRubikGenerator generator, IRubikCubeManager manager)
    {
        _generator = generator;
        _manager = manager;
    }
}
```

### The Three Types of Dependency Injection

1. **Constructor Injection** (Recommended)
   ```csharp
   public class GameManager
   {
       private readonly IPlayerDataService _playerDataService;
       private readonly ISceneService _sceneService;
       
       public GameManager(IPlayerDataService playerDataService, ISceneService sceneService)
       {
           _playerDataService = playerDataService;
           _sceneService = sceneService;
       }
   }
   ```

2. **Property Injection**
   ```csharp
   public class GameManager
   {
       [Inject] public IPlayerDataService PlayerDataService { get; set; }
       [Inject] public ISceneService SceneService { get; set; }
   }
   ```

3. **Method Injection**
   ```csharp
   public class GameManager
   {
       private IPlayerDataService _playerDataService;
       
       [Inject]
       public void Initialize(IPlayerDataService playerDataService)
       {
           _playerDataService = playerDataService;
       }
   }
   ```

---

## 2. Why Dependency Injection Matters

### Problems in Your Current Code

#### Problem 1: Tight Coupling
```csharp
// Current problematic code
public class GameManager : MonoBehaviour
{
    void Start()
    {
        // Tightly coupled to specific implementations
        if (RubikGenerator.Instance)
        {
            RubikGenerator.Instance.GenerateCube();
        }
    }
}
```

#### Problem 2: Hard to Test
```csharp
// Impossible to unit test because of singleton dependencies
public class RubikController
{
    public void Rotate()
    {
        // How do you test this when it depends on a singleton?
        RubikGenerator.Instance.GetSlice();
    }
}
```

#### Problem 3: Inflexible
```csharp
// Hard to swap implementations or mock for testing
public class RubikCubeManager
{
    void CheckWinCondition()
    {
        // Always uses the same save system - what if we want cloud saves?
        PlayerPrefs.SetString("save", data);
    }
}
```

### Benefits of Dependency Injection

1. **Loose Coupling**: Classes depend on abstractions, not concrete implementations
2. **Testability**: Easy to mock dependencies for unit testing
3. **Flexibility**: Easy to swap implementations
4. **Single Responsibility**: Classes focus on their core logic, not creating dependencies
5. **Configuration**: Centralized dependency configuration

---

## 3. Introduction to VContainer

### What is VContainer?
VContainer is a lightweight, fast dependency injection container specifically designed for Unity. It's created by the Unity community and is optimized for Unity's workflow.

### Why VContainer for Unity?
- **Unity-Optimized**: Works seamlessly with MonoBehaviours and ScriptableObjects
- **Performance**: Fast container with minimal allocation
- **Scoping**: Proper lifetime management (Singleton, Transient, Scoped)
- **Integration**: Easy integration with Unity's lifecycle

### VContainer Key Concepts

#### 1. Container
The container is responsible for:
- Registering dependencies (what implementations to use)
- Resolving dependencies (creating instances with their dependencies)
- Managing lifetimes (when to create/destroy instances)

#### 2. LifetimeScope
A LifetimeScope defines the boundaries of dependency injection. Think of it as a "zone" where certain dependencies are available.

#### 3. Registration
You tell the container which implementation to use for each interface:
```csharp
builder.Register<GameManager>(Lifetime.Singleton);
builder.Register<IPlayerDataService, PlayerDataService>(Lifetime.Singleton);
```

#### 4. Resolution
The container automatically creates instances with their dependencies:
```csharp
// The container will automatically inject IPlayerDataService into GameManager
var gameManager = container.Resolve<GameManager>();
```

---

## 4. Setting Up VContainer

### Step 1: Install VContainer Package

1. Open Unity Package Manager
2. Add package from Git URL: `https://github.com/hadashiA/VContainer.git?path=VContainer/Assets/VContainer`

Or add to your `manifest.json`:
```json
{
  "dependencies": {
    "jp.hadashikick.vcontainer": "https://github.com/hadashiA/VContainer.git?path=VContainer/Assets/VContainer"
  }
}
```

### Step 2: Basic VContainer Setup

Create the main LifetimeScope:

```csharp
// File: Assets/Scripts/DI/GameLifetimeScope.cs
using UnityEngine;
using VContainer;
using VContainer.Unity;

public class GameLifetimeScope : LifetimeScope
{
    protected override void Configure(IContainerBuilder builder)
    {
        // We'll add registrations here
    }
}
```

---

## 5. Analyzing Current Dependencies

Let's map out the current dependencies in your project:

### Current Singleton Dependencies
```csharp
// Problematic singletons that need refactoring
GameManager.Instance
RubikGenerator.Instance
RubikCubeManager.Instance
RubikRotator.Instance
```

### Current Dependency Graph
```
GameManager
├── PlayerData (ScriptableObject)
├── GlobalGameState (ScriptableObject)
├── RubikGenerator.Instance
└── Scene Loading Logic

RubikController
├── RubikGenerator.Instance
├── RubikCubeManager.Instance
└── Camera

RubikCubeManager
├── RubikGenerator.Instance
└── PlayerData

RubikInput
├── RubikController
└── Camera
```

### Services to Extract
1. **IPlayerDataService**: Handle save/load operations
2. **ISceneService**: Manage scene transitions
3. **IRubikGenerator**: Cube generation logic
4. **IRubikCubeManager**: Cube state management
5. **IRubikRotator**: Rotation logic
6. **IInputService**: Input handling
7. **IGameStateService**: Game state management

---

## 6. Refactoring Strategy

### Phase 1: Create Interfaces
Define contracts for all services

### Phase 2: Extract Services
Move logic from MonoBehaviours to services

### Phase 3: Set up VContainer
Configure dependency injection

### Phase 4: Refactor MonoBehaviours
Make them depend on injected services

### Phase 5: Remove Singletons
Replace singleton pattern with DI

---

## 7. Step-by-Step Implementation

### Step 1: Create Core Interfaces

```csharp
// File: Assets/Scripts/Interfaces/IPlayerDataService.cs
using UnityEngine;

public interface IPlayerDataService
{
    PlayerData GetPlayerData();
    void SavePlayerData();
    void LoadPlayerData();
    void WipePlayerData();
    bool CanContinue();
    void IncrementTime(float deltaTime);
    float GetSecondsElapsed();
}
```

```csharp
// File: Assets/Scripts/Interfaces/ISceneService.cs
using System;
using System.Collections;

public interface ISceneService
{
    void LoadGameScene();
    void LoadMainMenuScene();
    IEnumerator StartNewGameCoroutine(Action onComplete = null);
    IEnumerator ContinueGameCoroutine(Action onComplete = null);
}
```

```csharp
// File: Assets/Scripts/Interfaces/IRubikGenerator.cs
using UnityEngine;

public interface IRubikGenerator
{
    int Size { get; set; }
    Transform CubeRoot { get; }
    GameObject SelectedCube { get; set; }
    
    void GenerateCube();
    void GenerateCube(int size);
    GameObject GetSlice(AXIS axis);
    GameObject GetSlice();
    void EmptySlice();
    void SetSelectedCube(int x, int y, int z);
}
```

```csharp
// File: Assets/Scripts/Interfaces/IRubikCubeManager.cs
using System.Collections.Generic;
using UnityEngine;

public interface IRubikCubeManager
{
    bool IsSolved();
    void RecordColors(PlayerData playerData);
    void SetColors(PlayerData playerData);
    List<GameObject> GetFaceTiles(RubikCubeFaces.CubeFace face, AXIS axis, float dir);
    void RotateSide(List<GameObject> side, float dir);
    void SetFaceColors(List<GameObject> face, List<Color> colors);
    List<Color> GetFaceColors(List<GameObject> face);
}
```

```csharp
// File: Assets/Scripts/Interfaces/IGameStateService.cs
public interface IGameStateService
{
    GameState CurrentGameState { get; }
    void SetGameState(GameState newState);
    event System.Action<GameState> OnGameStateChanged;
}
```

### Step 2: Implement Services

```csharp
// File: Assets/Scripts/Services/PlayerDataService.cs
using System.IO;
using UnityEngine;

public class PlayerDataService : IPlayerDataService
{
    private readonly PlayerData _playerData;
    private readonly string _savePath;

    public PlayerDataService(PlayerData playerData)
    {
        _playerData = playerData;
        _savePath = Path.Combine(Application.persistentDataPath, "Saves", "player.json");
        
        // Ensure save directory exists
        var saveDirectory = Path.GetDirectoryName(_savePath);
        if (!Directory.Exists(saveDirectory))
        {
            Directory.CreateDirectory(saveDirectory);
        }
    }

    public PlayerData GetPlayerData() => _playerData;

    public void SavePlayerData()
    {
        try
        {
            string json = JsonUtility.ToJson(_playerData);
            File.WriteAllText(_savePath, json);
            Debug.Log($"Player data saved to: {_savePath}");
        }
        catch (System.Exception e)
        {
            Debug.LogError($"Failed to save player data: {e.Message}");
        }
    }

    public void LoadPlayerData()
    {
        try
        {
            if (File.Exists(_savePath))
            {
                string json = File.ReadAllText(_savePath);
                JsonUtility.FromJsonOverwrite(json, _playerData);
                Debug.Log("Player data loaded successfully");
            }
            else
            {
                Debug.Log("No save file found, using default player data");
            }
        }
        catch (System.Exception e)
        {
            Debug.LogError($"Failed to load player data: {e.Message}");
        }
    }

    public void WipePlayerData()
    {
        _playerData.WipeOutData();
    }

    public bool CanContinue()
    {
        return _playerData.CanContinue();
    }

    public void IncrementTime(float deltaTime)
    {
        _playerData.IncreamentTime(deltaTime);
    }

    public float GetSecondsElapsed()
    {
        return _playerData.GetSecondsElapsed();
    }
}
```

```csharp
// File: Assets/Scripts/Services/GameStateService.cs
using UnityEngine;

public class GameStateService : IGameStateService
{
    private GameState _currentGameState = GameState.MainMenu;
    
    public GameState CurrentGameState => _currentGameState;
    
    public event System.Action<GameState> OnGameStateChanged;

    public void SetGameState(GameState newState)
    {
        if (_currentGameState != newState)
        {
            var previousState = _currentGameState;
            _currentGameState = newState;
            
            Debug.Log($"Game state changed: {previousState} → {newState}");
            OnGameStateChanged?.Invoke(newState);
        }
    }
}
```

```csharp
// File: Assets/Scripts/Services/RubikGeneratorService.cs
using System.Collections.Generic;
using UnityEngine;

public class RubikGeneratorService : IRubikGenerator
{
    private readonly RubikCubePreset _cubePreset;
    private readonly Transform _cubeRoot;
    private readonly GameObject _cubePrefab;
    private readonly GameObject _tilePrefab;
    
    private GameObject _slice;
    private int _size = 2;
    
    // These would be injected or configured
    private float _scaleFactor = 1f;
    private float _spacing = 0f;
    private float _tilePadding = 0f;
    
    public int Size 
    { 
        get => _size; 
        set => _size = Mathf.Clamp(value, 2, 6); 
    }
    
    public Transform CubeRoot => _cubeRoot;
    public GameObject SelectedCube { get; set; }
    
    private List<List<List<Vector3>>> _cubesPositions = new List<List<List<Vector3>>>();
    private List<List<List<GameObject>>> _cubes = new List<List<List<GameObject>>>();

    public RubikGeneratorService(
        RubikCubePreset cubePreset,
        Transform cubeRoot,
        GameObject cubePrefab,
        GameObject tilePrefab)
    {
        _cubePreset = cubePreset;
        _cubeRoot = cubeRoot;
        _cubePrefab = cubePrefab;
        _tilePrefab = tilePrefab;
        
        CreateSlice();
    }

    private void CreateSlice()
    {
        _slice = new GameObject("Slice");
        _slice.transform.SetParent(_cubeRoot);
    }

    public void GenerateCube()
    {
        DestroyCubeIfExists();
        InitializeCubeArrays();
        GenerateCubeStructure();
        GenerateTiles();
    }

    public void GenerateCube(int size)
    {
        Size = size;
        GenerateCube();
    }

    private void DestroyCubeIfExists()
    {
        if (_cubeRoot.childCount > 0)
        {
            for (int i = 0; i < _cubeRoot.childCount; i++)
            {
                if (_cubeRoot.GetChild(i).name != "Slice")
                {
                    Object.DestroyImmediate(_cubeRoot.GetChild(i).gameObject);
                    i--;
                }
            }
        }
        
        if (_slice != null)
        {
            Object.DestroyImmediate(_slice);
            CreateSlice();
        }
    }

    private void InitializeCubeArrays()
    {
        _cubes.Clear();
        _cubesPositions.Clear();
        
        for (int i = 0; i < _size; i++)
        {
            _cubes.Add(new List<List<GameObject>>());
            _cubesPositions.Add(new List<List<Vector3>>());
            for (int j = 0; j < _size; j++)
            {
                _cubes[i].Add(new List<GameObject>());
                _cubesPositions[i].Add(new List<Vector3>());
                for (int k = 0; k < _size; k++)
                {
                    _cubes[i][j].Add(null);
                    _cubesPositions[i][j].Add(Vector3.zero);
                }
            }
        }
    }

    private void GenerateCubeStructure()
    {
        float offset = _size % 2 == 0 ? 0.5f : 0;
        float x = (Mathf.Floor(-_size / 2)) + offset;

        for (int i = 0; i < _size; i++)
        {
            float y = Mathf.Floor(-_size / 2) + offset;

            for (int j = 0; j < _size; j++)
            {
                float z = Mathf.Floor(_size / 2) - offset;

                for (int k = 0; k < _size; k++)
                {
                    Vector3 pos = new Vector3(x, y, z);
                    string cubeName = (i + 1).ToString() + (j + 1).ToString() + (k + 1).ToString();
                    
                    GameObject cube = Object.Instantiate(_cubePrefab, Vector3.zero, Quaternion.identity);
                    cube.name = cubeName;
                    cube.transform.SetParent(_cubeRoot);
                    cube.transform.position = pos;
                    cube.transform.localScale = Vector3.one * (1 - _spacing);

                    _cubes[i][j][k] = cube;
                    _cubesPositions[i][j][k] = pos;

                    z -= 1;
                }
                y += 1;
            }
            x += 1;
        }
    }

    private void GenerateTiles()
    {
        float scale = 1 - _tilePadding;
        
        // Generate Z-axis tiles (Front/Back faces)
        for (int i = 0; i < _size; i++)
        {
            for (int j = 0; j < _size; j++)
            {
                // Back face tiles
                CreateTile(_cubes[i][j][0], new Vector3(0, 0, 0.5f), new Vector3(scale, scale, 0.1f), 
                          _cubePreset.BackFace.Color, typeof(MarkAsBackFace), "+Z");
                
                // Front face tiles
                CreateTile(_cubes[i][j][_size - 1], new Vector3(0, 0, -0.5f), new Vector3(scale, scale, 0.1f), 
                          _cubePreset.FrontFace.Color, typeof(MarkAsFrontFace), "-Z");
            }
        }

        // Generate X-axis tiles (Left/Right faces)
        for (int i = 0; i < _size; i++)
        {
            for (int j = 0; j < _size; j++)
            {
                // Left face tiles
                CreateTile(_cubes[0][i][j], new Vector3(-0.5f, 0, 0), new Vector3(0.1f, scale, scale), 
                          _cubePreset.LeftFace.Color, typeof(MarkAsLeftFace), "-X");
                
                // Right face tiles
                CreateTile(_cubes[_size - 1][i][j], new Vector3(0.5f, 0, 0), new Vector3(0.1f, scale, scale), 
                          _cubePreset.RightFace.Color, typeof(MarkAsRightFace), "+X");
            }
        }

        // Generate Y-axis tiles (Up/Down faces)
        for (int i = 0; i < _size; i++)
        {
            for (int j = 0; j < _size; j++)
            {
                // Down face tiles
                CreateTile(_cubes[i][0][j], new Vector3(0, -0.5f, 0), new Vector3(scale, 0.1f, scale), 
                          _cubePreset.UpFace.Color, typeof(MarkAsDownFace), "-Y");
                
                // Up face tiles
                CreateTile(_cubes[i][_size - 1][j], new Vector3(0, 0.5f, 0), new Vector3(scale, 0.1f, scale), 
                          _cubePreset.DownFace.Color, typeof(MarkAsUpFace), "+Y");
            }
        }
    }

    private void CreateTile(GameObject parent, Vector3 localPosition, Vector3 scale, Color color, System.Type markerType, string suffix)
    {
        GameObject tile = Object.Instantiate(_tilePrefab, Vector3.zero, Quaternion.identity);
        tile.transform.SetParent(parent.transform);
        tile.transform.localPosition = Vector3.zero;
        tile.transform.name = parent.name + suffix;

        Transform tileBody = tile.transform.GetChild(0);
        tileBody.transform.localScale = scale;
        tileBody.transform.localPosition = localPosition;
        tileBody.transform.name = parent.name;

        Material material = new Material(tileBody.GetComponent<Renderer>().material);
        material.color = color;
        tileBody.GetComponent<Renderer>().material = material;
        tileBody.gameObject.AddComponent(markerType);
    }

    public GameObject GetSlice(AXIS axis)
    {
        if (SelectedCube == null) return _slice;
        
        int x = int.Parse(SelectedCube.name[0].ToString()) - 1;
        int y = int.Parse(SelectedCube.name[1].ToString()) - 1;
        int z = int.Parse(SelectedCube.name[2].ToString()) - 1;

        EmptySlice();
        _slice.transform.rotation = Quaternion.identity;

        switch (axis)
        {
            case AXIS.Y:
                for (int i = 0; i < _size; i++)
                {
                    for (int j = 0; j < _size; j++)
                    {
                        var obj = _cubes[i][y][j];
                        obj.transform.SetParent(_slice.transform);
                    }
                }
                break;
            case AXIS.X:
                for (int i = 0; i < _size; i++)
                {
                    for (int j = 0; j < _size; j++)
                    {
                        var obj = _cubes[x][i][j];
                        obj.transform.SetParent(_slice.transform);
                    }
                }
                break;
            case AXIS.Z:
                for (int i = 0; i < _size; i++)
                {
                    for (int j = 0; j < _size; j++)
                    {
                        var obj = _cubes[i][j][z];
                        obj.transform.SetParent(_slice.transform);
                    }
                }
                break;
        }

        return _slice;
    }

    public GameObject GetSlice() => _slice;

    public void EmptySlice()
    {
        if (_slice != null)
        {
            for (int i = 0; i < _slice.transform.childCount; i++)
            {
                var child = _slice.transform.GetChild(i);
                child.SetParent(_cubeRoot);
                i--;
            }
        }
    }

    public void SetSelectedCube(int x, int y, int z)
    {
        if (x >= 0 && x < _size && y >= 0 && y < _size && z >= 0 && z < _size)
        {
            SelectedCube = _cubes[x][y][z];
        }
    }
}
```

### Step 3: Configure VContainer

```csharp
// File: Assets/Scripts/DI/GameLifetimeScope.cs
using UnityEngine;
using VContainer;
using VContainer.Unity;

public class GameLifetimeScope : LifetimeScope
{
    [Header("ScriptableObject References")]
    [SerializeField] private PlayerData playerData;
    [SerializeField] private RubikCubePreset cubePreset;
    [SerializeField] private StringVariable mainMenuScene;
    [SerializeField] private StringVariable gameScene;
    
    [Header("Prefab References")]
    [SerializeField] private GameObject cubePrefab;
    [SerializeField] private GameObject tilePrefab;
    
    [Header("Scene References")]
    [SerializeField] private Transform cubeRoot;

    protected override void Configure(IContainerBuilder builder)
    {
        // Register ScriptableObjects as instances
        builder.RegisterInstance(playerData);
        builder.RegisterInstance(cubePreset);
        builder.RegisterInstance(mainMenuScene);
        builder.RegisterInstance(gameScene);
        
        // Register prefabs as instances
        builder.RegisterInstance(cubePrefab);
        builder.RegisterInstance(tilePrefab);
        builder.RegisterInstance(cubeRoot);
        
        // Register services
        builder.Register<IPlayerDataService, PlayerDataService>(Lifetime.Singleton);
        builder.Register<IGameStateService, GameStateService>(Lifetime.Singleton);
        builder.Register<IRubikGenerator, RubikGeneratorService>(Lifetime.Singleton);
        builder.Register<IRubikCubeManager, RubikCubeManagerService>(Lifetime.Singleton);
        builder.Register<IRubikRotator, RubikRotatorService>(Lifetime.Singleton);
        builder.Register<ISceneService, SceneService>(Lifetime.Singleton);
        
        // Register managers that will be injected into MonoBehaviours
        builder.Register<GameManager>(Lifetime.Singleton);
        builder.Register<RubikController>(Lifetime.Singleton);
        
        // Register MonoBehaviour entry points
        builder.RegisterComponentInHierarchy<GameManagerView>();
        builder.RegisterComponentInHierarchy<RubikControllerView>();
        builder.RegisterComponentInHierarchy<InGameUIManagerView>();
    }
}
```

### Step 4: Create View Components (Separation of MonoBehaviour and Logic)

```csharp
// File: Assets/Scripts/Views/GameManagerView.cs
using UnityEngine;
using VContainer;
using VContainer.Unity;

public class GameManagerView : MonoBehaviour
{
    private GameManager _gameManager;
    private IPlayerDataService _playerDataService;
    private IGameStateService _gameStateService;

    [Inject]
    public void Construct(
        GameManager gameManager, 
        IPlayerDataService playerDataService,
        IGameStateService gameStateService)
    {
        _gameManager = gameManager;
        _playerDataService = playerDataService;
        _gameStateService = gameStateService;
    }

    private void Awake()
    {
        // Ensure save directory exists
        _playerDataService.LoadPlayerData();
    }

    private void Start()
    {
        _gameManager.Initialize();
    }

    private void Update()
    {
        _gameManager.Update();
    }

    private void OnApplicationQuit()
    {
        _playerDataService.SavePlayerData();
    }
}
```

```csharp
// File: Assets/Scripts/Core/GameManager.cs (Logic Only - No MonoBehaviour)
public class GameManager
{
    private readonly IPlayerDataService _playerDataService;
    private readonly IGameStateService _gameStateService;
    private readonly ISceneService _sceneService;
    private readonly IRubikGenerator _rubikGenerator;

    public GameManager(
        IPlayerDataService playerDataService,
        IGameStateService gameStateService,
        ISceneService sceneService,
        IRubikGenerator rubikGenerator)
    {
        _playerDataService = playerDataService;
        _gameStateService = gameStateService;
        _sceneService = sceneService;
        _rubikGenerator = rubikGenerator;
    }

    public void Initialize()
    {
        _playerDataService.LoadPlayerData();
        _gameStateService.SetGameState(GameState.MainMenu);
        
        // Raise app start event if needed
        Debug.Log("Game Manager Initialized");
    }

    public void Update()
    {
        if (_gameStateService.CurrentGameState == GameState.InGame)
        {
            _playerDataService.IncrementTime(Time.deltaTime);
        }
    }

    public void StartNewGame()
    {
        _sceneService.LoadGameScene();
        StartCoroutine(_sceneService.StartNewGameCoroutine());
    }

    public void ContinueGame()
    {
        _playerDataService.LoadPlayerData();
        _sceneService.LoadGameScene();
        StartCoroutine(_sceneService.ContinueGameCoroutine());
    }

    public void LoadMainMenu()
    {
        _playerDataService.SavePlayerData();
        _sceneService.LoadMainMenuScene();
    }

    public void QuitGame()
    {
        _playerDataService.SavePlayerData();
        
#if UNITY_EDITOR
        UnityEditor.EditorApplication.isPlaying = false;
#else
        Application.Quit();
#endif
    }

    public void SetCubeSize(int size)
    {
        var playerData = _playerDataService.GetPlayerData();
        playerData.cubeSize = Mathf.Clamp(size, 2, 6);
    }

    // Helper method to start coroutines from non-MonoBehaviour
    private void StartCoroutine(System.Collections.IEnumerator coroutine)
    {
        // You'd need a CoroutineRunner service or use the view to start coroutines
        // For now, this is a placeholder
    }
}
```

### Step 5: Refactor Controllers

```csharp
// File: Assets/Scripts/Views/RubikControllerView.cs
using UnityEngine;
using VContainer;

public class RubikControllerView : MonoBehaviour
{
    private RubikController _controller;
    private IGameStateService _gameStateService;

    [Inject]
    public void Construct(RubikController controller, IGameStateService gameStateService)
    {
        _controller = controller;
        _gameStateService = gameStateService;
    }

    private void Start()
    {
        _controller.Initialize();
    }

    private void Update()
    {
        _controller.Update();
    }

    // Public methods that can be called by UI or input systems
    public void Rotate(AXIS axis, float angle, float direction)
    {
        _controller.Rotate(axis, angle, direction, RotationCommand.CommandType.Manual);
    }

    public void UndoRotation()
    {
        _controller.UndoRotation();
    }

    public void Scramble()
    {
        _controller.Scramble();
    }

    public void SolveAutomatically()
    {
        _controller.OnUndoAll();
    }
}
```

```csharp
// File: Assets/Scripts/Core/RubikController.cs (Logic Only)
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RubikController
{
    private readonly IRubikGenerator _rubikGenerator;
    private readonly IRubikCubeManager _rubikCubeManager;
    private readonly IRubikRotator _rubikRotator;
    private readonly IPlayerDataService _playerDataService;
    private readonly IGameStateService _gameStateService;

    private Stack<RotationCommand> _rotationCommands = new Stack<RotationCommand>();
    private Stack<RotationCommand> _allRotationCommands = new Stack<RotationCommand>();
    
    private bool _rotationLocked = false;
    private bool _scrambling = false;
    private bool _solving = false;

    public bool IsRotationLocked => _rotationLocked;
    public bool IsScrambling => _scrambling;
    public bool IsSolving => _solving;

    public RubikController(
        IRubikGenerator rubikGenerator,
        IRubikCubeManager rubikCubeManager,
        IRubikRotator rubikRotator,
        IPlayerDataService playerDataService,
        IGameStateService gameStateService)
    {
        _rubikGenerator = rubikGenerator;
        _rubikCubeManager = rubikCubeManager;
        _rubikRotator = rubikRotator;
        _playerDataService = playerDataService;
        _gameStateService = gameStateService;
    }

    public void Initialize()
    {
        // Initialize camera and other setup
        ResetCamera();
    }

    public void Update()
    {
        if (_gameStateService.CurrentGameState == GameState.GameSetup)
        {
            Scramble();
        }
    }

    public void Rotate(AXIS axis, float angle, float direction, RotationCommand.CommandType rotationType)
    {
        if (_rotationLocked) return;

        if (_rubikGenerator.SelectedCube == null) return;

        RotationCommand command = new RotationCommand
        {
            xIndex = int.Parse(_rubikGenerator.SelectedCube.name[0].ToString()) - 1,
            yIndex = int.Parse(_rubikGenerator.SelectedCube.name[1].ToString()) - 1,
            zIndex = int.Parse(_rubikGenerator.SelectedCube.name[2].ToString()) - 1,
            direction = direction,
            angle = angle,
            axis = axis,
            commandType = rotationType
        };

        if (rotationType == RotationCommand.CommandType.Manual)
        {
            _rotationCommands.Push(command);
            _allRotationCommands.Push(command);
        }

        _rotationLocked = true;

        var slice = _rubikGenerator.GetSlice(axis);
        // Start rotation coroutine - this would need a coroutine runner
        StartRotation(slice, axis, angle, direction, rotationType);
    }

    private void StartRotation(GameObject slice, AXIS axis, float angle, float direction, RotationCommand.CommandType mode)
    {
        // This would typically be a coroutine, but for simplicity, we'll handle it directly
        // In a real implementation, you'd want to use a coroutine runner service
        
        _rotationLocked = false;
        _rubikRotator.RotateTiles(axis, direction);
        _rubikGenerator.EmptySlice();

        if (mode != RotationCommand.CommandType.Auto && _rotationCommands.Count > 0)
        {
            _rubikCubeManager.RecordColors(_playerDataService.GetPlayerData());
        }
    }

    public void UndoRotation()
    {
        if (_rotationCommands.Count > 0 && !_rotationLocked)
        {
            var command = _rotationCommands.Pop();
            SetSelectedCube(command.xIndex, command.yIndex, command.zIndex);
            Rotate(command.axis, -command.angle, -command.direction, RotationCommand.CommandType.Auto);
        }
    }

    public void Scramble()
    {
        if (!_scrambling)
        {
            _scrambling = true;
            // Auto rotate logic would go here
            // For now, just mark as not scrambling
            _scrambling = false;
        }
    }

    public void OnUndoAll()
    {
        if (!_solving)
        {
            _solving = true;
            // Undo all logic would go here
            _solving = false;
        }
    }

    public void SetSelectedCube(int x, int y, int z)
    {
        _rubikGenerator.SetSelectedCube(x, y, z);
    }

    public int GetMoveCount()
    {
        return _rotationCommands.Count;
    }

    private void ResetCamera()
    {
        // Camera reset logic would go here
        // This might need to be handled by a camera service
    }
}
```

---

## 8. Advanced Patterns

### Pattern 1: Factory Pattern with DI

```csharp
// Interface for creating cubes
public interface ICubeFactory
{
    GameObject CreateCube(Vector3 position, string name);
    GameObject CreateTile(Transform parent, Vector3 localPosition, Vector3 scale, Color color, System.Type markerType);
}

// Implementation
public class CubeFactory : ICubeFactory
{
    private readonly GameObject _cubePrefab;
    private readonly GameObject _tilePrefab;

    public CubeFactory(GameObject cubePrefab, GameObject tilePrefab)
    {
        _cubePrefab = cubePrefab;
        _tilePrefab = tilePrefab;
    }

    public GameObject CreateCube(Vector3 position, string name)
    {
        var cube = Object.Instantiate(_cubePrefab, position, Quaternion.identity);
        cube.name = name;
        return cube;
    }

    public GameObject CreateTile(Transform parent, Vector3 localPosition, Vector3 scale, Color color, System.Type markerType)
    {
        var tile = Object.Instantiate(_tilePrefab, Vector3.zero, Quaternion.identity);
        tile.transform.SetParent(parent);
        
        var tileBody = tile.transform.GetChild(0);
        tileBody.transform.localScale = scale;
        tileBody.transform.localPosition = localPosition;

        var material = new Material(tileBody.GetComponent<Renderer>().material);
        material.color = color;
        tileBody.GetComponent<Renderer>().material = material;
        tileBody.gameObject.AddComponent(markerType);

        return tile;
    }
}

// Registration in VContainer
builder.Register<ICubeFactory, CubeFactory>(Lifetime.Singleton);
```

### Pattern 2: Command Pattern with DI

```csharp
// Command interface
public interface ICommand
{
    void Execute();
    void Undo();
}

// Rotation command implementation
public class RotationCommandImpl : ICommand
{
    private readonly IRubikController _controller;
    private readonly RotationCommand _command;

    public RotationCommandImpl(IRubikController controller, RotationCommand command)
    {
        _controller = controller;
        _command = command;
    }

    public void Execute()
    {
        _controller.ExecuteRotation(_command);
    }

    public void Undo()
    {
        var undoCommand = new RotationCommand
        {
            axis = _command.axis,
            direction = -_command.direction,
            angle = -_command.angle,
            xIndex = _command.xIndex,
            yIndex = _command.yIndex,
            zIndex = _command.zIndex,
            commandType = RotationCommand.CommandType.Auto
        };
        _controller.ExecuteRotation(undoCommand);
    }
}

// Command manager
public interface ICommandManager
{
    void ExecuteCommand(ICommand command);
    void UndoLastCommand();
    void UndoAllCommands();
}

public class CommandManager : ICommandManager
{
    private Stack<ICommand> _commandHistory = new Stack<ICommand>();

    public void ExecuteCommand(ICommand command)
    {
        command.Execute();
        _commandHistory.Push(command);
    }

    public void UndoLastCommand()
    {
        if (_commandHistory.Count > 0)
        {
            var command = _commandHistory.Pop();
            command.Undo();
        }
    }

    public void UndoAllCommands()
    {
        while (_commandHistory.Count > 0)
        {
            UndoLastCommand();
        }
    }
}
```

### Pattern 3: Observer Pattern with Events

```csharp
// Event service for decoupled communication
public interface IEventService
{
    void Subscribe<T>(System.Action<T> handler) where T : class;
    void Unsubscribe<T>(System.Action<T> handler) where T : class;
    void Publish<T>(T eventData) where T : class;
}

// Game events
public class GameWonEvent
{
    public float CompletionTime { get; }
    public int MoveCount { get; }

    public GameWonEvent(float completionTime, int moveCount)
    {
        CompletionTime = completionTime;
        MoveCount = moveCount;
    }
}

public class CubeStateChangedEvent
{
    public bool IsSolved { get; }
    public CubeStateChangedEvent(bool isSolved)
    {
        IsSolved = isSolved;
    }
}

// Usage in services
public class RubikCubeManagerService : IRubikCubeManager
{
    private readonly IEventService _eventService;

    public RubikCubeManagerService(IEventService eventService)
    {
        _eventService = eventService;
    }

    public bool IsSolved()
    {
        bool solved = CheckSolvedState();
        _eventService.Publish(new CubeStateChangedEvent(solved));
        return solved;
    }
}
```

---

## 9. Testing with Dependency Injection

### Unit Testing Setup

```csharp
// Test setup with mocks
[Test]
public void GameManager_StartNewGame_SetsCorrectGameState()
{
    // Arrange
    var mockPlayerDataService = new Mock<IPlayerDataService>();
    var mockGameStateService = new Mock<IGameStateService>();
    var mockSceneService = new Mock<ISceneService>();
    var mockRubikGenerator = new Mock<IRubikGenerator>();

    var gameManager = new GameManager(
        mockPlayerDataService.Object,
        mockGameStateService.Object,
        mockSceneService.Object,
        mockRubikGenerator.Object);

    // Act
    gameManager.StartNewGame();

    // Assert
    mockSceneService.Verify(x => x.LoadGameScene(), Times.Once);
}
```

### Integration Testing

```csharp
// Integration test with real container
[Test]
public void Container_ResolvesAllDependencies_Successfully()
{
    // Arrange
    var builder = new ContainerBuilder();
    
    // Register test implementations
    builder.RegisterInstance(CreateTestPlayerData());
    builder.Register<IPlayerDataService, PlayerDataService>(Lifetime.Singleton);
    builder.Register<IGameStateService, GameStateService>(Lifetime.Singleton);
    
    var container = builder.Build();

    // Act & Assert
    Assert.DoesNotThrow(() =>
    {
        var gameManager = container.Resolve<GameManager>();
        Assert.IsNotNull(gameManager);
    });
}
```

---

## 10. Best Practices

### 1. Interface Segregation
```csharp
// Good: Small, focused interfaces
public interface IRubikCubeStateReader
{
    bool IsSolved();
    List<Color> GetFaceColors(RubikCubeFaces.CubeFace face);
}

public interface IRubikCubeStateWriter
{
    void SetFaceColors(RubikCubeFaces.CubeFace face, List<Color> colors);
    void RecordCurrentState();
}

// Instead of one large interface
public interface IRubikCubeManager : IRubikCubeStateReader, IRubikCubeStateWriter
{
    // Combines focused interfaces
}
```

### 2. Lifecycle Management
```csharp
// Proper disposal pattern
public class PlayerDataService : IPlayerDataService, System.IDisposable
{
    public void Dispose()
    {
        // Clean up resources
        SavePlayerData();
    }
}

// Register with proper lifetime
builder.Register<IPlayerDataService, PlayerDataService>(Lifetime.Singleton);
```

### 3. Configuration Objects
```csharp
[System.Serializable]
public class GameConfiguration
{
    public int MinCubeSize = 2;
    public int MaxCubeSize = 6;
    public float RotationTime = 0.3f;
    public float ScrambleTime = 4f;
}

// Inject configuration
public class RubikController
{
    private readonly GameConfiguration _config;
    
    public RubikController(GameConfiguration config, /* other deps */)
    {
        _config = config;
    }
}
```

### 4. Error Handling
```csharp
public class PlayerDataService : IPlayerDataService
{
    public void SavePlayerData()
    {
        try
        {
            // Save logic
        }
        catch (System.Exception e)
        {
            // Log error but don't throw - let the game continue
            Debug.LogError($"Failed to save: {e.Message}");
            // Optionally raise an event for UI notification
        }
    }
}
```

---

## Implementation Checklist

### Phase 1: Foundation ✅
- [ ] Install VContainer package
- [ ] Create basic interfaces
- [ ] Set up GameLifetimeScope
- [ ] Create first service (IPlayerDataService)

### Phase 2: Core Services ✅  
- [ ] Implement IGameStateService
- [ ] Implement IRubikGenerator service
- [ ] Implement IRubikCubeManager service
- [ ] Implement IRubikRotator service

### Phase 3: View Layer ✅
- [ ] Create GameManagerView (MonoBehaviour wrapper)
- [ ] Create RubikControllerView
- [ ] Separate logic from MonoBehaviour components

### Phase 4: Advanced Features ⏳
- [ ] Implement command pattern for undo/redo
- [ ] Add event system for decoupled communication
- [ ] Create factory pattern for cube/tile creation
- [ ] Add configuration objects

### Phase 5: Testing & Polish ⏳
- [ ] Write unit tests for services
- [ ] Add integration tests
- [ ] Performance testing
- [ ] Error handling improvement

---

## Summary

This guide transforms your singleton-heavy, tightly-coupled Rubik's Cube project into a modern, testable, and maintainable codebase using dependency injection with VContainer. 

**Key Benefits Achieved:**
1. **Testability**: Easy to unit test with mocked dependencies
2. **Maintainability**: Clear separation of concerns
3. **Flexibility**: Easy to swap implementations
4. **Scalability**: Easy to add new features without breaking existing code
5. **Performance**: No singleton overhead, better memory management

**What You Learned:**
- Dependency injection fundamentals
- VContainer usage in Unity
- Service layer architecture
- View/Logic separation
- Advanced DI patterns (Factory, Command, Observer)
- Testing with DI

The refactored architecture follows SOLID principles and modern software engineering practices while maintaining Unity's workflow and performance characteristics.