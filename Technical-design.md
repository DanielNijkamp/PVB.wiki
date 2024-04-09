## Summary

### Purpose of Document

This document is to give some context on the technical side of our project

## Project work environment

### Engine & Language

We decided to work in `Unity engine (2022.3.19f1)` and subsiquently use `C#` as our engine and programming language of choice. this is because our development team is not used to unreal engine and we did not want to take big risks with our development such as trying out new engines or languages that we have little to no experience with.

#### Additional packages

The lead dev decided to add some packages to improve the speed of development or something that would be handy in the long run:

* [`Riderflow`](https://www.jetbrains.com/riderflow/): Overal usefull tool for Unity, includes in-editor script editor, labeling in scene, and some other tools
* [`CineMachine`](https://unity.com/unity/features/editor/art-and-design/cinemachine): Popular and usefull camera tool.
* [`NaughtyAttributes`](https://assetstore.unity.com/packages/tools/utilities/naughtyattributes-129996): Extended use inside the editor which is nice to enforce a specific behaviour.
* [`TextMeshPro`](https://docs.unity3d.com/Manual/com.unity.textmeshpro.html): Package for extending UI,
* [`Input system`](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.8/manual/index.html): Event-based input system from Unity, Usefull for lots of reasons


### Art

`Blender` and `Maya` are used to create 3D models

`Adobe Photoshop` is used to create UI or other 2d things

### Additional Tools

For our IDE some use `Jetbrains Rider` while some use `Visual studio`. other then that we use [`Live Markdown Preview`](https://markdownlivepreview.com/) to edit markdown

### Version control

We use `Github` and `Git` for our version control as the developers already have lots of experience with it and we did not want to overwhelm the artists with newer stuff that they might not know alot about. 

Another website we could have used instead of github was bitbucket but that is personal preference from the lead developer

Github also has alot of usefull github actions that we can use in our workflow files. we do not know if actions can also be used outside of github so we didnt try other platforms.

### Scrum

We use trello to plan our sprints and keep track of everything in userstories and todos. Another choice we could have made was to use github projects which also offers alot of features and integration inside github with pull requests and automation. but since we did not want to take any risks we chose to use trello instead

## Development

### Gameplay flow

//explanation + flowchart

### Features

Here are links to documentation about every feature we have:

[Features tab](https://github.com/DanielNijkamp/PVB/wiki/Features)

### Event-based architecture

A game does not have to be complex, almost all scripts can be simplified using events. Objects only really need to 1 or 2 of these things:
* Have internal logic and be able to fire events.
* Have external method that are ment to be subscribed to a event

Because Unity supports a way for us to serialize events and do all the wiring inside the editor instead of via code the scripts becomes very simple. this does mean that you do more work inside the editor but this keeps the scripts clean in terms of code. the only drawback is that the wiring with events like this is done in compile-time and cannot be done in run-time. this means if you were to instantiate a object it has to have references inside itself to any dependancy and method it wants to call from that dependancy.

This way we get multiple benefits:
* Small and simpler scripts
* High re-usability
* Low coupling
* Only keeping nessicary parts of the code

Here is a script that uses events cleverly:

```cs
[RequireComponent(typeof(CharacterController))]
    public sealed class Movement : MonoBehaviour
    {
        [Header("Dependencies")] 
        private DirectionMediator directionMediator;
        
        [Header("Settings")]
        [SerializeField] private float speed;
        [SerializeField] private float rotationSpeed;

        private CharacterController character;
    
        private Vector2 moveInput;
        private Vector2 rotateInput;
        
        private void Start()
        {
            character = GetComponent<CharacterController>();
            directionMediator = FindObjectOfType<DirectionMediator>();
        }
        
        private void FixedUpdate()
        {
            Vector3 moveDirection = directionMediator.TransformInput(moveInput);
            var move = new Vector3(moveDirection.x, 0, moveDirection.y) * (speed * Time.deltaTime);
            
            character.Move(move);
        
            if (move != Vector3.zero)
            {
                Quaternion targetRotation = Quaternion.LookRotation(move);
                Quaternion smoothedRotation = Quaternion.Lerp(transform.rotation, targetRotation, rotationSpeed * Time.deltaTime);
                transform.rotation = smoothedRotation;
            }
        }
    
        public void Move(InputAction.CallbackContext context)
        {
            moveInput = context.ReadValue<Vector2>();
        }
        public void Rotate(InputAction.CallbackContext context)
        {
            rotateInput = context.ReadValue<Vector2>();
        }
        
    }
```

We really only need to focus on the Move and Rotate methods that are called via unity's new input system. they will retrive the vector 2 and store it inside this object where it then can be used inside the FixedUpdate. the movement should not be event-based but the input to create that movement can be event-based


### Conditional collision

For collision when using layers we use the exclude layers feature of rigidbodies and colliders to make objects only collide with what they have to. which in our case is usually always the player.






