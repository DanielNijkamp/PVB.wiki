# Code convention

To keep development rapid the decision is made to keep the code convention minimal as not to disrupt the speed of development. This is also to make sure development are not foccused on the naming and rather be focussed on the structure of their code. poorly written code with perfect naming would still be poorly written code.

## Code improvement:

To create the best code possible use these following points alongside common sense and input from fellow teammates. these points will not only make your code more readable but also more maintainable and less coupled.  
These points should be used either in small code parts or the development of entire features. they can provide elegant, simple and easily understandable solutions to otherwise complex problems
h

<ul>
 <li><a href="https://en.wikipedia.org/wiki/Don%27t_repeat_yourself">DRY(Do Not Repeat Yourself)</a>: Keep repittition at a minimum</li>
 <li><a href="https://en.wikipedia.org/wiki/SOLID">SOLID </a>: Use solid principles sparingly where you see it fit to make sure your code is easier to work with.</li>
 <li><a href="https://www.c-sharpcorner.com/UploadFile/e6a07d/pillars-of-oop/">Pillars of OOP</a>: abstraction, encapsulation, inheritance, and polymorphism</li>
 <li><a href="https://refactoring.guru/design-patterns">Design patterns </a>: These again can provide elegant solutions where the issues seen in your context allign with the reasoning of using a certain pattern</li>
 <li><a href="https://en.wikipedia.org/wiki/Coupling_(computer_programming)#:~:text=In%20software%20engineering%2C%20coupling%20is,of%20the%20relationships%20between%20modules.&text=Coupling%20is%20usually%20contrasted%20with%20cohesion.">Decoupling </a>: Make sure your code is not super hard-coded and coupled. use common decoupling practices to avoid this.</li>
</ul>

## C# Code conventions:

### Class naming: 

Classes should always use PascalCasing

### [Ternary operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/conditional-operator):

Use ternary operator when you need `do this or else` logic with a single condition

Example:

```cs
Public bool IsEmpty(string value)
{
    return value == string.empty ? true : false;
}

```
You can also format it like this when the code is too long:

```cs
camera.transform.position = isStart 
                    ? Vector3.Lerp(camera.transform.position, endPosition.position, t)
                    : Vector3.Lerp(camera.transform.position, startPosition.position, t);
```

### Variable naming:

Public variables should always use PascalCasing

Private variables should always use camelCasing

Assume that variables with different access modifiers use camelCasing. 

### Relative naming:

A class named `Player` should not have variables with the prefix of `player`

So: 

### Bad
```cs
public class Player
{
    private float playerHealth;
}
```


### Good
```cs
public class Player
{
    private float health;
}
```

### Use [`sealed`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed) keyword

When a class is not meant to be inherited from use the `sealed` keyword. this will 


### Use [`Namespaces`](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/namespaces)

Use namespace to scope certain scripts into a catagory

Example:
```cs
Namespace UI
{
    public sealed class HUD : MonoBehaviour
}
```
```cs
Namespace Interactables
{
    public abstract class Powerup : MonoBehaviour
}
```

### Comments:

Dont use comments if you want to explain your code, for this we create documentation inside the wiki.


### Variable access levels:

local variables should use pascalCase.
local variables can be stored with the `var` keyword aslong as the righthand type is readable and is understandable to the reader


### Iterations:

the use of for and foreach does not really matter. whoever it is preffered to use foreach since it is much more readable. if performance becomes an issue use a `for` loop. 

If any iteration is needed to be done in a non-performance critical context consider the use of LINQ statements as these also provide much more readable code at the cost of minimal performance loss.

### Compiling:

Code should be compiled without errors and should not hurt the game performance in a significant way. The code should also not be able to crash the application if its not intended to crash.

### Abstraction: 

Abstract classes do not need a `base`. 
Interfaces should be named using the `I` prefix 

### Booleans:

Booleans should be named with the `is` prefixed. so for example:

isPressed, isDead, isFired etc.

### Brackets:

Bad example:
```cs
public void AddItem(){
    
}
```

Good example:
```cs
public void AddItem()
{
    
}
```

### Methods/functions:

methods should always be PascalCase

methods should also be named after their action. if a action only gets and returns a value have it be named Get.
if a method should do something make the method name reflect the change that methods should make. 
Make sure the methods names are not too long and try to seperate logic in seperate methods to compose your logic in a readable way.

Methods also should always have brackets and not be made 1 line

Example:

```cs
public void DoTask()
{
    
}
```

### Async & await

When creating `async` method or `async Task` make sure you always await them. 
Calling async methods synchronously might result in a application freeze or other unexpected behaviour if not being careful. 

---
## Unity conventions:

### Use [`[RequireComponent]`](https://docs.unity3d.com/ScriptReference/RequireComponent.html)
Use RequireComponent whenever the gameobject that the script you are currently working on needs a specific gameobject.

Examples:
```cs
    [RequireComponent(typeof(TextMeshProUGUI))]
    public class ScoreUI : MonoBehaviour
```

```cs
    [RequireComponent(typeof(Rigidbody), typeof(Collider))]
    public sealed class ForceCollider : MonoBehaviour
```

### Use [`partial`](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/partial-classes-and-methods) classes for Gizmos

If you are creating a script that utilizes Gizmos to show information in the editor to help the person working with the script understand what they are doing. make 2 partial class where 1 contains your actual logic, and the other inside `Gizmos/Scripts` folder. 

Example:

```cs
namespace Movement
{
    public partial sealed class Player : Monobehaviour
    //logic
}


```

```cs
namespace Gizmos
{
    public partial sealed class Player : Monobehaviour

    private void OnDrawGizmosSelected()
    {
        //code to display gizmos
    }
}


```

### Use [`[SerializeField]`](https://docs.unity3d.com/ScriptReference/SerializeField.html)

Use [SerializeField] when you want to make a value in the inspector tweakable. try to subsitute public variables with private + serializefield. other class do not need to know about values only you as the developer set via the inspector

---
## Design conventions:

### Logic & UI seperation

When creating a ingame system that has to be displayed by some UI element like text, slider value or some other UI element. try to make the system self-isolated and do what its supposed to:

Example:

```cs
public abstract class ScoreSystem : MonoBehaviour
{
    [field : SerializeField] protected int score { get; set; }
    [field: SerializeField] protected UnityEvent<int> onValueChanged;


    public virtual void AddPoints(string value)
    {
        onValueChanged?.Invoke(score);
    }
   
}
```
`onValueChanged` when invoked will also pass the newly updated score to any listeners who need it


```cs
public sealed class LifeUI : MonoBehaviour
{
    private TextMeshProUGUI output;
    
    private void Start()
    {
        output = GetComponent<TextMeshProUGUI>();
    }

    public void UpdateUI(int lifeCount)
    {
        output.text = $"{lifeCount.ToString()}X";
    }
}
```
This method can now be added to the event in unity and the value is automatically passed to the UI without it being public and hardcoded


### Event-driven programming:

Try to break down components of your game into smallers parts that follow these responsabilities:

* Tell something to do something
* Be able to be told something and do something

With the first it means creating UnityEvents to be able to broadcast messages without tight coupling.

The second should be that you have components that listen to these events and do something in response.

For example: A input system should fire a event when a key is fired. the player then responds to this and is able to move in a certain way based on that event. if it wants it can also fire a different event when it moves or some other action happens. that way another system or script can do something based on that information.

Another example could be a timer where it has its own logic on when to fire a event. maybe on every second, minute or hour. it can also be told to stop or start via the outside. 