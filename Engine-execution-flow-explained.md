## Introduction

The Astralbrew engine uses the Scene as its main execution unit. You can vizualize the Scene as a part of your gameplay that can be isolated from the rest without losing its integrity. For example, the game's title screen can have its own scene. That also applies for the options menu, level selector, inventory screen, a single level and/or map etc.


## So what exactly is a Scene?

A scene is a well-defined sequence of instructions that has does the following during its lifetime:

- **Initializes** all the resources it needs;
- **Runs** the game logic;
- **Closes** itself and lets room for the next scene to execute.

![The working principle of Scenes](https://user-images.githubusercontent.com/70803115/218321415-ca95eeee-7249-4ee2-8073-2598fa8cf862.png)
<p align="center"> <i>The working principle of Scenes</i> </p>

Let's take it apart:

### Initialize - `init()`

At this step, the scene loads the graphics, creates and sets any variables needed during its run, or other special entities (timers, effects, events).

```C++
void init() override
{
    score = 0;
}
```

### Run - `run()/frame()`

Once everything has been loaded, the effective scene execution begins. The game logic executes per-frame instructions in an endless loop, or until some conditions are met. Each frame is executed at 59.73 Hz, or about 60 times per second. This is where most of the fun happens, meaning all the stuff about _"I press button A to shoot the enemy"_ is placed here.

Two main things happen in a single loop step, in this order:

- checking key input
- executing the frame

```C++
void frame() override
{
    if(player->hit(enemy))
        score++;
}

void on_key_down(void* scene, void* _keys)
{
    int keys = (int)_keys;
    if(keys && Keys::A)
    {
        player->shoot();
    }
}
```

### Close - `close()`

At any point during the `run()` stage, a close message can be sent, which causes the scene to halt its execution, free its allocated resources and dispose itself. After the scene unloads, a new scene can take its place following its usual cycle (init->run->close).

```C++
    ...
    if(keys & Keys::Start)
    {
        close()->next(new TitleScene());
    }
```

<hr/>

${\color{red}  \textbf{Important!}}$ During its lifetime, the scene has **complete control** over the GBA system. That being said, **no more than ONE scene must exist at the same time**!

Let's illustrate all the story above through an example:

```C++

#include <Astralbrew>

using namespace Astralbrew;

#include "cat.asset.h"
#include "dog.asset.h"

// Scene A displays a cat moving to the right
class SceneA : public GenericScene
{
    Sprite* cat;   
    void init() override;
    void frame() override;
};

// Scene B displays a dog moving to the right
class SceneB : public GenericScene
{
    Sprite* dog;
    void init() override;
    void frame() override;
};

void SceneA::init()
{		
    // initialize ancestor (the GenericScene makes it a lot easier for us to deal with backgrounds and sprites)
    GenericScene::init();		
    // tell the engine we want a new sprite
    cat = create_sprite(new Sprite(SIZE_32x32));
    // set the graphics for the cat sprite
    cat->add_frame(new ObjFrame(&ROA_cat, 0, 0));
    // place the cat at the top left of the screen
    cat->set_position(0,0);
}		

void SceneA::frame()
{
    if(cat->x()<80)	
    {
        // move the cat to the middle of the screen
        cat->move(1,0);		
    }
    else
    {
        // once the cat arrives at destination (x=80), close this scene and proceed with SceneB
        close()->next(new SceneB());
    }
    GenericScene::frame();		
}	

// pretty much the exact same stuff here :
void SceneB::init()
{		
    GenericScene::init();		
    dog = create_sprite(new Sprite(SIZE_32x32));
    dog->add_frame(new ObjFrame(&ROA_dog, 0, 0));
    dog->set_position(0,0);
}		

void SceneB::frame()
{
    if(dog->x()<80) 
        dog->move(1,0);
    else
        close()->next(new SceneA());
    GenericScene::frame();	
}	

// this line specifies the game's entry point. 
// This is the scene that will be executed first
astral_launch(SceneA)

```

If a lot of this stuff is new to you right now, don't worry. Everything will be clarified in the rest of this wiki.

Now that we've seen the main concept, let's try a [Hello world](https://github.com/Astralbrew/Tutorial/wiki/Hello-world,-Astralbrew!)

For interested folks, this may answer some of your possible questions: [Scene - should I (not) do X?](https://github.com/Astralbrew/Wiki/wiki/Scene---should-I-(not)-do-X%3F)
