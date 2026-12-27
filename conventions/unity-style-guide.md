# MVHS Game Programming — Unity / C# Style Guide

## Purpose

It is important we write code that other people can understand, fix, and build on. A working game is only part of a successful project. Your code should also make sense to your teammates, and you when you come back to it a month from now.

This guide is the standard we will use to create our games in Unity. It is not the only correct way to write C#, and other studios have their own. What matters is that we **all follow the same one**, including when we use AI-assisted development.

## How We Use This Guide
You do not need to memorize this guide. If you are reading it before you have written any code, much of it will not make sense yet, and that is okay. Professional developers look things up in their studio's style guide all the time, and we will use ours the same way.

For now, skim the headings so you know what is here. Then come back when you need it:

- While you are coding: Look up a rule when you are not sure how to name, format, or organize something.
- Before you submit: Go through the checklist in Section 8.
- During code reviews: Use the guide to give and receive helpful feedback. We look at whether the code works correctly first, then at how consistent and easy to maintain it is. We will learn these conventions a little at a time.


## 1. Naming conventions

Use meaningful names that communicate the purpose of the identifier. Follow these conventions in student-written C# scripts.

| Identifier | Convention | Example |
| --- | --- | --- |
| Class, struct, enum | PascalCase | `PlayerMovement`, `GameState` |
| Interface | PascalCase with an I prefix | `IDamageable` |
| Method | PascalCase | `SpawnEnemy()` |
| Property | PascalCase | `CurrentHealth` |
| Event | PascalCase | `OnHealthChanged` |
| Enum member | PascalCase | `GameState.Playing` |
| Constant | PascalCase | `MaxPlayers` |
| Private field (including serialized fields) | m_PascalCase | `m_MoveSpeed` |
| Local variable | camelCase | `moveDirection` |
| Method parameter | camelCase | `damageAmount` |

- Use nouns for classes and data, and action-oriented names for methods.
- Name Boolean values so that they read like a true-or-false condition: `isGrounded`, `m_HasTarget`, `CanJump()`.
- Prefer full descriptive names over unexplained abbreviations. Common terms such as UI, ID, and conventional loop counters such as `i` are acceptable where clear.
- Avoid vague names such as `thing`, `temp2`, `doStuff`, or `x` when they conceal meaning.
- Use units in names where ambiguity matters: `m_CooldownSeconds` or `m_RotationDegreesPerSecond`.

Avoid:

```csharp
private float s;
private bool b;

private void DoStuff(float a)
{
    s = a;
}
```

Preferred:

```csharp
private float m_MoveSpeed;
private bool m_IsGrounded;

private void SetMoveSpeed(float speed)
{
    m_MoveSpeed = speed;
}
```

## 2. Formatting

### Required

- Indent by four spaces per level, this is the default setting.
- Put opening and closing braces on their own lines (Allman style).
- Always use braces for control statements, even when their bodies contain one statement.
- Write one statement and one variable declaration per line.
- Use spaces after commas and around binary operators (for example, `=`, `+`, `==`, `&&`).
- Use explicit types when declaring variables. C# can figure out a variable's type for us with `var`, but we will not use it.
- Use blank lines to separate methods and logically distinct groups of statements.
- Format code before submitting it or merging it into the team's shared branch. 

Avoid:

```csharp
if (score>=10){
    UnlockDoor(); PlaySound();
}
```

Preferred:

```csharp
if (score >= 10)
{
    UnlockDoor();
    PlaySound();
}
```

### Recommended

- Aim for lines under approximately 120 characters; split long arguments and expressions across lines when doing so improves readability.
- Avoid compressing logic into clever one-line expressions if a readable alternative is available.

## 3. Script and class organization

- Each MonoBehaviour script should contain one main component class. Its filename must match the class name exactly (including capitalization).
- Give each component a clear responsibility: movement, health, spawning, scoring, and so on.
- Keep methods focused on a specific task. Extract complex or repeated logic into appropriately named methods.
- State the access modifier explicitly on classes and members where C# permits one.
- Keep fields and implementation details private unless another class genuinely needs access. Expose necessary behavior through methods, properties, or events.
- Do not expose fields as public merely to make them editable in the Unity Inspector.

Keep related members close together when that makes a script easier to follow.

### Inspector fields

Use `[SerializeField]` for private fields that designers or developers configure in the Inspector.

Avoid:

```csharp
public float moveSpeed = 5f;
```

Preferred:

```csharp
[SerializeField]
private float m_MoveSpeed = 5f;
```

Use Inspector attributes when they make components easier for teammates to configure:

```csharp
[Header("Movement")]
[Tooltip("Movement speed in Unity units per second.")]
[SerializeField, Min(0f)]
private float m_MoveSpeed = 5f;
```

Group related settings with `[Header]` when useful. Add tooltips to settings whose meaning, units, or valid values are not obvious. Use attributes such as `[Min]` or `[Range]` where appropriate; they do not replace necessary runtime validation.

**Unity caution:** Renaming serialized fields can cause existing Inspector values or references to be lost. Coordinate field renames with teammates; when needed, use `[FormerlySerializedAs]` to preserve existing serialized data.

## 4. Unity-specific programming practices

These expectations apply once the corresponding Unity concepts have been covered.

- Use `Awake()` for appropriate initialization and component references; use `Start()` when initialization needs to occur before the first frame update but after initial Awake calls. Do not assume a particular execution order between separate components.
- Use `Update()` for frame-based input and logic where appropriate. Do not add empty lifecycle methods to scripts.
- Use `FixedUpdate()` for physics simulation work when appropriate to the API. Scale manual frame-based movement by time when expressing speed per second; do not apply an extra time multiplier to APIs that already expect a velocity or otherwise handle time.
- Cache component references when they are repeatedly needed. Avoid unnecessary object searches or expensive work every frame.
- Check required references and handle invalid states appropriately rather than allowing unexplained runtime errors.
- Use named constants for fixed meaningful values and serialized fields for tunable gameplay values. Ordinary values such as zero, one, and loop bounds do not automatically require constants.
- Prefer separate focused components over a single script that controls every system in a scene.
- Use appropriate component, layer, tag, physics, and collision configuration instead of hard-coded object names for gameplay decisions.

For example, a gameplay setting should communicate what the number means:

```csharp
[SerializeField]
private float m_RespawnDelaySeconds = 3f;
```

### Events and communication

- Give events names that communicate what happened, such as `OnHealthChanged`, `OnEnemyDestroyed`, or `OnGameEnded`.
- Use the `event` keyword with an `Action` when other objects should subscribe but should not invoke or overwrite the event themselves.
- Name event-handler methods clearly, for example `HandleOnHealthChanged()`.
- When a listener should receive events only while enabled, subscribe in `OnEnable()` and unsubscribe in `OnDisable()`. Other subscription lifetimes may call for different cleanup.
- Use static events only when the event is intentionally shared across instances. Avoid using static state or global managers as a substitute for well-defined component responsibilities.

```csharp
private void OnEnable()
{
    m_HealthComponent.OnHealthChanged += HandleOnHealthChanged;
}

private void OnDisable()
{
    m_HealthComponent.OnHealthChanged -= HandleOnHealthChanged;
}
```

This example assumes `m_HealthComponent` has been assigned and initialized before the listener subscribes.

## 5. Comments and documentation

Comments should help readers understand something that the code cannot communicate on its own.

- Explain the reason for non-obvious decisions, algorithms, assumptions, or workarounds.
- Document required setup, such as assigning a prefab or reference that a component depends on.
- Use descriptive method names instead of adding comments that merely repeat the operation.
- Keep comments accurate when updating code. Remove obsolete comments and unnecessary commented-out code from final submissions.
- Use TODO comments to identify specific unfinished work during development. Remove completed TODOs and communicate any unresolved required work before submission.

Avoid:

```csharp
// Subtract damage from health.
m_CurrentHealth -= damageAmount;
```

Preferred (when true of the mechanic):

```csharp
// Clamp health so the UI never displays a negative value.
m_CurrentHealth = Mathf.Max(0, m_CurrentHealth - damageAmount);
```

XML documentation comments (`///`) are recommended for reusable public tools or APIs when they explain usage or parameters that are not self-explanatory.

## 6. Unity project and asset organization

Organize project assets so another developer can find and safely modify them. We will use the **Project Directory Creator** tool in the **MVHS Unity Editor Tools** suite. 

```text
Assets/Project/
    Art/
        Animations/
        Animators/
        Materials/
        Models/
        Shaders/
        Sprites/
        Textures/
        VFX/
        Fonts/
    Audio/
        Music/
        SFX/
    Libraries/
    PhysicsMaterials/
    Prefabs/
    Scenes/
    ScriptableObjects/
    Scripts/
    UI/
```

- Use descriptive PascalCase names for  scripts, scenes, prefabs, assets, and GameObjects (e.g., `MainMenu`, `EnemySpawner`, `RobotEnemy`, `Level01`).
- Give hierarchy objects meaningful names instead of leaving names such as `GameObject (4)`, `Cube (2)`, or `New Sprite`.
- Use subfolders when they serve a clear purpose rather than placing every file in one folder.
- Keep imported assets organized. Do not rename or restructure third-party packages just to conform to this guide.
- Only Move or rename Unity assets through the Unity Editor so their metadata stays associated with them.
- Do not delete or ignore required Unity `.meta` files. Commit them alongside their assets so references remain intact across computers.
- Coordinate major folder reorganizations and prefab or scene changes before merging them into a shared project.

## 7. Example: a well-organized component

This component illustrates the expected style once encapsulation, Unity lifecycle functions, and events have been taught. 

**HealthComponent.cs**

```csharp
using System;
using UnityEngine;

public class HealthComponent : MonoBehaviour
{
    [Tooltip("Health when the object is initialized.")]
    [SerializeField, Min(1)]
    private int m_MaxHealth = 100;

    private int m_CurrentHealth;

    public int CurrentHealth => m_CurrentHealth;

    public event Action<int> OnHealthChanged;

    private void Awake()
    {
        m_CurrentHealth = m_MaxHealth;
    }

    public void TakeDamage(int damageAmount)
    {
        if (damageAmount <= 0)
        {
            return;
        }

        int newHealth = Mathf.Max(0, m_CurrentHealth - damageAmount);

        if (newHealth == m_CurrentHealth)
        {
            return;
        }

        m_CurrentHealth = newHealth;
        OnHealthChanged?.Invoke(m_CurrentHealth);
    }
}
```

Notice that the file and class names match; configuration is private but available in the Inspector; the component's internal health is protected from external assignment; and other components can subscribe to health changes without the `HealthComponent` needing to know who they are.

## 8. Before you submit or request a code review

- [ ] Files, types, methods, fields, and variables follow naming conventions.
- [ ] Code is formatted consistently and uses braces.
- [ ] Scripts have clear responsibilities and readable methods.
- [ ] Inspector references and settings have been configured.
- [ ] Comments explain important decisions instead of repeating code.
- [ ] Unused code, unnecessary debug messages, and completed TODOs are removed.
- [ ] Assets and hierarchy objects are named and organized.
- [ ] The project compiles and the changed functionality has been tested.
- [ ] **I can explain and take responsibility for every part of my submitted code, including permitted AI-assisted code.**

