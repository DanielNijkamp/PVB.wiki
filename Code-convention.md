# Code convention

This document is seperated into 3 catagories:

* C# code conventions: Code conventions that apply specificly for C# code seperate from Unity
* Unity code conventions: Conventions that apply when using C# with Unity
* Design conventions: Rules that dictate the way you should code. this is to improve code quality. these should not be seen as the holy scriptures as the previous 2 conventions but best practice that should be applied where it is deemed fit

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

### [`DRY(Do Not Repeat Yourself)`](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself)
Keep repitition at a minimum, do not have double logic or try to combine logic that is being executed multiple times into a single method. 


Bad Example:

```cs
public class SoundPlayer : Monobehaviour
{
    //initialization
    private AudioSource audiosource;
    
    public void Start()
    {
        audiosource = GetComponent<AudioSource>();
    }
    
    public void PlayDeathSound(AudioClip deathSound)
    {
        audiosource.clip = deathsound;
        audiosource.Play();
    }
    
    public void PlayJumpSound(AudioClip jumpSound)
    {
        audiosource.clip = jumpSound;
        audiosource.Play();
    }
    
    public void PlayMoveSound(AudioClip moveSound)
    {
        audiosource.clip = moveSound;
        audiosource.Play();
    }
    
}
```
Good Example:

```cs
public class SoundPlayer : Monobehaviour
{
    //initialization
    private AudioSource audiosource;
    
    public void Start()
    {
        audiosource = GetComponent<AudioSource>();
    }
    
    public void PlaySound(AudioClip clip)
    {
        audiosource.clip = clip;
        audiosource.Play();
    }
    
}
```

The bad example is just repeating simular logic we can squash down into 1 method that can be re-used. this saved time and headaches


 
 
### [`SRP(Single Responsability Principle)`](https://en.wikipedia.org/wiki/Single_responsibility_principle)

Classes or objects should only have one responsability and should not do 2 things. for example: a highscore system should **only** keep track of the highscore. it should not also handle UI changes or checking when to add the highscore. this can all be seperated into seperate classes or objects that have their own responsability.

Example:

```cs
using System;

//Calculator class only calculates and does not need to know about how to represent it to the user
public class Calculator
{
    public int Add(int num1, int num2) => num1 + num2;

    public int Subtract(int num1, int num2) => num1 - num2;

    public int Multiply(int num1, int num2) => num1 * num2;

    public double Divide(int num1, int num2)
    {
        if (num2 == 0) throw new DivideByZeroException("Cannot divide by zero.");
        return (double)num1 / num2;
    }
}

//Usage of calculator class
public class Program
{
    public static void Main(string[] args)
    {
        Calculator calculator = new Calculator();

        //Here we can see that the representation is handled outside the calculator class

        Console.WriteLine("3 + 5 = " + calculator.Add(3, 5));
        Console.WriteLine("10 - 4 = " + calculator.Subtract(10, 4));
        Console.WriteLine("2 * 6 = " + calculator.Multiply(2, 6));

        try
        {
            Console.WriteLine("8 / 2 = " + calculator.Divide(8, 2));
            Console.WriteLine("4 / 0 = " + calculator.Divide(4, 0));
        }
        catch (DivideByZeroException ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}

```
### [`KISS(Keep It Simple Stupid!)`](https://www.baeldung.com/cs/kiss-software-design-principle#:~:text=KISS%20stands%20for%20Keep%20It,complexity%20as%20much%20as%20possible.)

Kiss means we as the programmer should always favour simplicity over complexity in our code. when creating a class or object it should not be over-engineered. this will make it a headache to work with for the original creator and others who need to maintain the code. use the simplest option to create the functionality you need. 



<details>
<summary>Here is a bad example of how to over-engineer and create very badly written code for a main menu:</summary>
<br>

```cs
public class MainMenuUI : MonoBehaviour
{
    private MenuScreens _screenState = MenuScreens.RoomType;
    private MenuScreens _gameType = MenuScreens.CreateRoom;

    [SerializeField, Tooltip("This array needs to be filled with Gameobject Parents that hold the buttons")] private GameObject[] _selectables;
    private List<Image> _buttons = new List<Image>();
    private int _currentSelectedButton = 0;

    [SerializeField, Tooltip("Updates the text that shows the player what settings has currently been selected")] private TextMeshProUGUI _selectedWeather;
    [SerializeField, Tooltip("Is used when the code updates the bussyness of a room")] private TextMeshProUGUI[] _roomStats;

    private void Start()
    {
        for (int i = 0; i < transform.childCount; i++)
        {
            transform.GetChild(i).gameObject.SetActive(false);
        }

        transform.GetChild(0).gameObject.SetActive(true);
        SetupButtons(_screenState);
    }

    /// <summary>
    /// Moves this scripts gameObject based on the offset of every screen element, this function will also store the buttons if they are present
    /// </summary>
    /// <param name="newScreen"></param>
    private void ChangeScreen(MenuScreens newScreen)
    {
        if (_screenState == newScreen) return;

        transform.GetChild((int)_screenState).gameObject.SetActive(false);
        transform.GetChild((int)newScreen).gameObject.SetActive(true);

        transform.GetComponent<RectTransform>().anchoredPosition = -ReturnNewOffset(newScreen);

        SetupButtons(newScreen);
        _screenState = newScreen;
    }

    /// <summary>
    /// Returns the offset of a screen 
    /// </summary>
    /// <param name="newScreen"></param>
    /// <returns></returns>
    private Vector3 ReturnNewOffset(MenuScreens newScreen) => new Vector3(transform.GetChild((int)newScreen).GetComponent<RectTransform>().anchoredPosition.x, 0, 0);

    /// <summary>
    /// Grabs all the "buttons" : Image that are children of the _selectables[]
    /// </summary>
    /// <param name="newScreen"></param>
    private void SetupButtons(MenuScreens newScreen)
    {
        _buttons.Clear();

        for (int i = 0; i < _selectables[(int)newScreen].transform.childCount; i++)
        {
            if (_selectables[(int)newScreen].transform.GetChild(i).GetComponent<Image>())
            {
                _buttons.Add(_selectables[(int)newScreen].transform.GetChild(i).GetComponent<Image>());
            }
        }

        if (newScreen == MenuScreens.CharacterSelection && !_buttons.Contains(transform.GetChild((int)newScreen).GetChild(2).GetComponent<Image>())) _buttons.Add(transform.GetChild((int)newScreen).GetChild(2).GetComponent<Image>());

        for (int i = 0; i < _buttons.Count; i++)
        {
            _buttons[i].gameObject.transform.localScale = new Vector3(1, 1, 1);
        }

        _currentSelectedButton = 0;
        _buttons[_currentSelectedButton].gameObject.transform.localScale = new Vector3(1.2f, 1.2f, 1.2f);
    }

    /// <summary>
    /// Using the Joystick input of the VR Controller to allow the player to scroll through the different buttons
    /// </summary>
    /// <param name="direction"></param>
    public void ScrollThroughButtons(float direction)
    {
        int previousButton = _currentSelectedButton;
        if (direction < -0.7f) _currentSelectedButton += 1;
        else if (direction > 0.7f) _currentSelectedButton -= 1;

        if (_currentSelectedButton > _buttons.Count - 1) _currentSelectedButton = _buttons.Count - 1;
        else if (_currentSelectedButton < 0) _currentSelectedButton = 0;

        _buttons[previousButton].gameObject.transform.localScale = new Vector3(1, 1, 1);
        _buttons[_currentSelectedButton].gameObject.transform.localScale = new Vector3(1.2f, 1.2f, 1.2f);
    }

    /// <summary>
    /// If the player presses the "A" button, this function will try to figure out what to do based on the current Screen that is presented
    /// and the current button the player is standing on
    /// </summary>
    public void SolveButtonSelected()
    {
        switch (_screenState)
        {
            case MenuScreens.RoomType:
                if (_buttons[_currentSelectedButton].name == "Host")
                {
                    _gameType = MenuScreens.CreateRoom;
                    ChangeScreen(MenuScreens.CreateRoom);
                }
                else if (_buttons[_currentSelectedButton].name == "Join")
                {
                    _gameType = MenuScreens.JoinRoom;
                    ChangeScreen(MenuScreens.JoinRoom);
                }
                break;
            case MenuScreens.CreateRoom:
                if (_buttons[_currentSelectedButton].name == "Play") Debug.Log("Player is going to host a Game");
                else if (_buttons[_currentSelectedButton].name == "Character Selection") ChangeScreen(MenuScreens.CharacterSelection);
                else if (_buttons[_currentSelectedButton].name == "Global Settings") ChangeScreen(MenuScreens.GlobalSettings);
                else if (_buttons[_currentSelectedButton].name == "Back") ChangeScreen(MenuScreens.RoomType);
                break;
            case MenuScreens.JoinRoom:
                if (_buttons[_currentSelectedButton].name == "Play")
                {
                    RandomizeRoomStats();
                    ChangeScreen(MenuScreens.ServerList);
                }
                else if (_buttons[_currentSelectedButton].name == "Character Selection") ChangeScreen(MenuScreens.CharacterSelection);
                else if (_buttons[_currentSelectedButton].name == "Back") ChangeScreen(MenuScreens.RoomType);
                break;
            case MenuScreens.CharacterSelection:
                if (_buttons[_currentSelectedButton].name == "Back")
                {
                    if (_gameType == MenuScreens.CreateRoom) ChangeScreen(MenuScreens.CreateRoom);
                    else if (_gameType == MenuScreens.JoinRoom) ChangeScreen(MenuScreens.JoinRoom);
                }
                break;
            case MenuScreens.GlobalSettings:
                if (_buttons[_currentSelectedButton].name == "Back")
                {
                    if (_gameType == MenuScreens.CreateRoom) ChangeScreen(MenuScreens.CreateRoom);
                    else if (_gameType == MenuScreens.JoinRoom) ChangeScreen(MenuScreens.JoinRoom);
                }
                else if(_buttons[_currentSelectedButton].name == "Day") _selectedWeather.text = "Current Setting: Day";
                else if(_buttons[_currentSelectedButton].name == "Evening") _selectedWeather.text = "Current Setting: Evening";
                else if(_buttons[_currentSelectedButton].name == "Night") _selectedWeather.text = "Current Setting: Night";
                break;
            case MenuScreens.ServerList:
                if (_buttons[_currentSelectedButton].name == "Back") ChangeScreen(MenuScreens.JoinRoom);
                else if(_buttons[_currentSelectedButton].name.StartsWith("Server") && !_buttons[_currentSelectedButton].transform.GetChild(1).GetComponent<TextMeshProUGUI>().text.StartsWith("5/5")) Debug.Log("Player is going to Join a Game");
                break;
        }
    }

    /// <summary>
    /// Randomizes the bussyness of a room
    /// </summary>
    private void RandomizeRoomStats()
    {
        for (int i = 0; i < _roomStats.Length; i++)
        {
            _roomStats[i].text = Random.Range(0, 6) + "/5";
        }
    }
}
```
<br>
</details>

### [`Pillars of OOP`](https://www.freecodecamp.org/news/four-pillars-of-object-oriented-programming/)

These are fairly self-explanitory but here are the 4 pillars:
* Abstraction: Hide away implementions details inside something
* Encapsulation: Limit what code other objects can access from your object
* Inheritance: Let one object aquire properties from another object
* Polymorphism: the provision of a single interface to entities of different types

The reason this is inside the code convention is to display its importance as a tool that can be used in the right context. not a strict rule that should be implemented everywhere. these should only be used when it provides a elegant solution to a problem. 

For example: if we have a pickup that can be picked up but we need to have different implementation we can use inheritance for this. The `PickUp` base class can provide base functionality for it to be able to be picked up. any derived/concrete class can then implement its own logic on what should happen when that actually occurs.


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