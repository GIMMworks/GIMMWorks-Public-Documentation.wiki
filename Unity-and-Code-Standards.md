This document outlines the C# coding standards for Unity projects to ensure we have clean, readable, and efficient code. Team members should aim to follow these guidelines to maintain consistency and an ease of collaboration with other members.


## General Principles

1. **Clean and Readable Code**: Code should be easy to read and understand. Readability is extremely important for future developers to return to and understand quickly.
2. **Consistency**: Aim to stick to one coding style throughout the project to avoid inconsistencies.
3. **Efficiency**: Write performant code that avoids unnecessary allocations or computations. For example:

```c#
void Update()
{ 
	GameObject player = GameObject.FindGameObjectWithTag("Player");
	
	if (player != null)
	{ 
		// Perform some operation 
	} 
}
```

The above example can be used occasionally, but is a heavy call when used often. Since many projects we make need to be efficient to run on less-powerful devices, we should try to avoid using too many calls like this. Instead, an example of more efficient code could be through a few instanced classes and managers to hold references between scripts and game objects.

***

### 1. Regions

Use `#region` directives to organize and group related code. This makes it easier to navigate larger scripts. Additionally, it makes a larger block of code easily collapsible. However, it is good not to overuse regions, as having nested regions can make code more difficult to navigate from user to user.

```c#
#region Variables
[SerializeField] float movementSpeed;
[SerializeField] Transform playerTransform;
#endregion

#region Unity Methods
private void Awake()
{
	...
}

private void Update()
{
	...
}
#endregion

#region Custom Methods
/// <summary>
/// ...
/// </summary>
private void HandleMovement()
{
	...
}

...
#endregion
```

- If a script has a very short section, regions might not be necessary.
- Use meaningful region names (e.g. Variables, Unity Methods, Custom Methods, etc.)

***

### 2. Use `[SerializeField]` Instead of Public Variables

Public variables are exposed to other scripts, leading to potential bugs or unintentional access. Use `[SerializeField]` to make private fields editable in the Unity inspector while still keeping encapsulation.

#### Bad Practice
```c#
public float speed;
```

#### Good Practice
```c#
[SerializeField] private float speed;
```
or
```c#
[SerializeField] float speed;
```
When making a private variable, **private** does not necessarily need to be stated, as it is the default access modifier in C#. Essentially, this is personal preference. However, **private** should still be used when declaring a method.

You can also use a **property** with getters and setters to make a variable accessible from outside the immediate script.

[Unity Documentation](https://docs.unity3d.com/ScriptReference/SerializeField.html)

***

### 3. Commenting

#### Inline Comments
Add comments to explain unclear logic and long, complex sections of code. Avoid over-commenting on code that is simple and already clear.

#### Summary Comments for Methods
Use [XML documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/) comments for all custom methods to describe their purpose, parameters, and return values.

```c#
/// <summary>
/// Moves the player based on input.
/// </summary>
/// <param name="direction">Direction vector</param>
private void MovePlayer(Vector3 direction)
{
	...
}
```

***

### 4. Naming Conventions

- **Variables**: Use `camelCase` for private and public variables and `PascalCase` for public properties. Can also start private variables with an underscore to differentiate further from public variables (e.g. `_numSandwiches`)
- **Methods**: Use `PascalCase`
- **Constants**: Use `UPPER_SNAKE_CASE` (e.g. `MAX_LIVES`)
- **Namespaces**: Use `PascalCase`

[Microsoft Naming Conventions Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/identifier-names)

***

### 5. Method and Class Design

- **Single Responsibility Principle:** Each method or class should handle a single responsibility.
- Aim to keep methods short and focused.
- Use descriptive method and class names, with helpful comments where applicable.

[Microsoft Method Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)
[Microsoft C# Best Practices (Including the Single Responsibility Principle)](https://learn.microsoft.com/en-us/archive/msdn-magazine/2014/may/csharp-best-practices-dangers-of-violating-solid-principles-in-csharp)

***

### 6. Avoid Hard-Coding Values

Use constants, enums, and ScriptableObjects instead of hard-coded values for improved scalability. This isn't always necessary to follow, but is a good habit to get into for larger projects.

#### Bad Practice
```c#
playerHealth = 100;
```

#### Good Practice
```c#
[SerializeField] private int playerHealth = MAX_HEALTH;
private const int MAX_HEALTH = 100;
```

***

### 7. Decoupling Code

Decoupling and composition have the goal of reducing dependencies between components, making the code more modular.

**Principles of Decoupling**
1. **Minimize Direct Dependencies**: Avoid hardcoding direct dependencies between classes or components.
	- User interfaces or abstract classes for ease of use and modular practices.
#### Comparison of Interfaces vs. Abstract Classes
| **Feature**                | **Interfaces**                             | **Abstract Classes**                         |
| -------------------------- | ------------------------------------------ | -------------------------------------------- |
| **Use Case**               | Behavior shared across unrelated classes.  | Classes that share a base structure.         |
| **Multiple Inheritance**   | A class can implement multiple interfaces. | A class can only inherit one abstract class. |
| **Default Implementation** | No default implementation needed.          | Can provide default method implementations.  |
##### [Interface Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/interfaces)

##### [Abstract Documentation](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)

2. **Event-Driven Communication**: Use Unity's `UnityEvent` or C# events to allow components to communicate with each other without tightly coupling them.

```cs
public class Health : MonoBehaviour
{
	public event Action<float> OnHealthChanged;

	private float health = 100;

	public void TakeDamage(float damage)
	{
		health -= damage;
		OnHealthChanged?.Invoke(health);
	}
}

public class UIHealthBar : MonoBehaviour
{
	[SerializeField] private Health playerHealth;

	private void OnEnable()
	{
		playerHealth.OnHealthChanged += UpdateHealthBar;
	}

	private void OnDisable()
	{
		playerHealth.OnHealthChanged -= UpdateHealthBar;
	}

	private void UpdateHealthBar(float currentHealth)
	{
		...
	}
}
```

[UnityEvent Documentation](https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html)

***

### 8. Unity-Specific Best Practices

1. **Cache References**: Avoid repeated calls to expensive Unity methods (e.g., `GetComponent`, `Find`, etc.). Instead, if you need to use these, call once early, and store in a variable:
```cs
private Rigidbody rb;

private void Awake()
{
	rb = GetComponent<Rigidbody>();
}
```
2. **Resource References**: Similar to cache references above, resource functions should only be called once early if possible. Resources.Load is a very helpful function, but is also very expensive. More info can be found on the [Official Documentation](https://docs.unity3d.com/ScriptReference/Resources.html).
3. **Avoid `Update` When Possible**: Use event-driven programming or coroutines where appropriate.
4. **Object Pooling**: If you are frequently instantiating or destroying objects (e.g., projectiles, enemies), use [object pooling](https://docs.unity3d.com/2021.3/Documentation/ScriptReference/Pool.ObjectPool_1.html) to better optimize performance. This recycles the objects instead of actually destroying and instantiating them.
5. **Use Coroutines for Asynchronous Operations**: [Coroutines](https://docs.unity3d.com/ScriptReference/Coroutine.html) are useful for handling time-based events (e.g., cooldowns, animations) without blocking the main thread.
6. **Organize Assets**
	- **Folders**: Use a consistent folder structure (e.g., `Scenes`, `Scripts`, `Prefabs`, `Resources`, `Materials`, `Audio`, etc.)
7. **Organize Scene Hierarchy**: Keep a clean hierarchy in the Scene view, grouping objects into descriptive parent objects (e.g., `Managers`, `Setup`, `Player`, `Environment`, `Canvases`). Additionally, children game objects should also be grouped when applicable.
    **IMPORTANT** - If a game object has a script that uses DoNotDestroyOnLoad(), it cannot be a child of another game object.
8. **Work in Separate Scenes**: Unity can get funky with source control, so it is important when working with a group to work in a separate scene than everyone else. This can even be a duplicate scene, but it needs to be its own to best avoid merge conflicts down the line.
9. **Project Auditor**: A good way to ensure efficiency is to use the [Project Auditor](https://github.com/Unity-Technologies/ProjectAuditor) plugin. It can help you to analyze assets, settings, and scripts throughout the Unity project and produces a report on its findings.

***

### 9. Avoid Magic Numbers

**Magic numbers** are a numeric or text value in code that has no clear meaning or explanation. Adding comments can make the values more clear, but it is better to use variables and constants if possible.

#### Bad Practice
```c#
if (lives < 3)
{
	...
}
```

#### Good Practice
```c#
private const int LOW_LIFE_THRESHOLD = 3;

if (lives < LOW_LIFE_THRESHOLD)
{
	...
}
```

***

### 10. Error Handling

Use Unity's logging system (`Debug.Log`, `Debug.LogWarning`, `Debug.LogError`) for debugging. Return meaningful error messages to help find the potential cause of a bug.

***

### 12. Version Control and Code Reviews

- Commit often with descriptive commit messages.
- Review code to ensure it meets standards during pull requests.
