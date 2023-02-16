## **Constructor** vs **init()**

Consider the following scenario:

```C++
class SceneA : public SomeScene
{
public:
    SceneA()  { /* ... */  }
    void init() override  { /* ... */  }
};
```

Let's talk about the difference between the class constructor and the `init()` method. Both do some job of _initializing_, right? True! But there is a little thing you need to know. The constructor is responsible for initializing the **effective Scene object** while `init()` is intended for other hardware and/or logical initializers. The constructor always executes before the init(), therefore it would be nice to know which part of your initializer code you place where.

Let's check this code implementing `SceneA`'s methods above:

```C++
SceneA()
{
    Hardware::BackgroundPalette[0] = Colors::Red; // set transparent/backdrop color to Red
}

void init() override
{
    SomeScene::init(); // this will most likely REWRITE the transparent color we set above!

    // we are not guaranteed Red will be the transparent color
}
```

In most cases, the solution to that is to place our requirement at the end of the initialization:

```C++
void init() override
{
    SomeScene::init();
    Hardware::BackgroundPalette[0] = Colors::Red;    
}
```
However, the class members are not affected by the place where you initialize them. You can set a variable like `highscore` in the constructor as well as in the `init()` method. 

Therefore, the rules are simple:

- **initialize your class variables anywhere**
- **but non-Scene specific jobs go in the `init()` method**

The `GenericScene`'s **`require(...)`** methods _are not considered hardware-related_ and must always go **before the `init()`**.

```C++
class SceneA : public GenericScene {
    MapInfo* bitmap = require_map(&ROA_my_bitmap); // this calls somewhere before the declared constructor
};

class SceneA : public GenericScene {
    MapInfo* bitmap;
    SceneA() {
        bitmap = require_map(&ROA_my_bitmap); // same effect
    }
};

class SceneA : public GenericScene {
    MapInfo* bitmap;
    void init() override {
        GenericScene::init();
        bitmap = require_map(&ROA_my_bitmap); // DON'T!
    }
};

``` 

## Correctly using `close()` and `next()`

As I mentioned before, a Scene is like a master object completely subduing the GBA system and only a single Scene instance must exist at a given time.

While scene transitioning (the code flow from the close() to the following next()) you need to be careful not to have two instantiated scenes, or access an inexistent one. You'll see what I mean in the examples that follow.

Your safest bet is to call `close->next(new TheNextScene())` and everything should be fine. But what if your next scene depends on some parameters you set during the current scene?

```C++

class LevelSelector : public Scene {

    int level_id = 0;

    void on_key_down(void* sender, void* _keys) {
        int keys = (int)_keys;
        if(keys & Keys::A) {
            close()->next(new LevelScene(this->level_id));
        }
    }
};
```

Even though it's not obvious, this is a biig no-no. _So what's the problem?_ Internally, the close() method internally calls `delete this;` which self destroys the current running scene, along with all its data. Which means that trying to access `this->level_id` after closing the scene will read from a memory zone out in the wild, which is no longer guaranteed to contain the real `level_id` but some random junk data. This is why you shouldn't do something like the code above.

Instead, you need to make a backup of your relevant data:

```C++
void on_key_down(void* sender, void* _keys) {
    int keys = (int)_keys;
    if(keys & Keys::A) {
        // we rescue the level id and save it on stack where it's safe for a while
        int bak_level_id = this->level_id; 
        // bak_level_id exists and contains the expected level id
        close()->next(new LevelScene(bak_level_id));
    }
}
```

For more complex computations, you can use the following trick:

```C++

// splitting close()->next(...) into its two component parts

/* Backup relevant data before close */

auto* scenecom = close();

/* anything between close() and next() must NOT access variables of
   the freshly destroyed scene.
*/

// create scene with some parameters
MyScene* scene = new MyScene(...);

// commute to the next scene
scenecom->next(scene);
```

That `scenecom` is a pointer to a _Scene Intercommuniation Object_, whose sole purpose is to launch the `next()` scene.

## I want to run a piece of code once a number of frames passes

You're a brilliant coder and you find this working approach:

```C++
int frame_count = 0;

void do_my_repetitive_code(void* sender, void* args) { ... }

void frame() override {
    frame_count++;
    if(frame_count==10) {
        do_my_repetitive_code();
        frame_count = 0;
    }
}
```

I congratulate you for this solution, but with Astralbrew you can write a cleaner code, using a specialized `ScheduledTask` object

```C++
BindingObjectScheduledTask my_task = BindingObjectScheduledTask(&MyScene::do_my_repetitive_code, this, 10, 0);

void do_my_repetitive_code(void* sender, void* args) { ... }

void init() override {
    schedule_task(&my_task);
}

```

First, you declare a `BindingObjectScheduledTask` (which is basically a task running with respect to a class instance), for which you specify the function you want to run repeatedly, its owner object, the frame lapse between two consecutive calls and how many times it should execute (0 means infinite times, -1 means never). You need to register the task with the `schedule_task` method so the scene will know to call it when needed. When you no longer need the task to run, call `unschedule_task(&my_task)` to make the scene forget about it.

The advantage of task scheduling is that you can run multiple tasks without needing to keep track of the timings. 

**Do not use _too many_ tasks!** The GBA isn't some multithreaded beast, so bloating the game loop with tons of small tasks will end up affecting your performance.

## Once is a lifetime event

Let's say you want something to happen exactly once in your code. Something like this:

```C++
bool boost_given = false;

void give_boost() { ... }

void on_key_down(void* sender, void* _keys) {
    int keys = (int)_keys;
    if(keys & Keys::Select) {
        if(!boost_given) {
            give_boost();
            boost_given = true;
        }
    }
}
```

The first time player presses Select, they receive some sort of boost. But if Select is pressed twice, nothing will happen. This is a `OneTimeAction`!

```C++

OneTimeAction give_boost_action = OneTimeAction(&MainScene::give_boost, this);

void give_boost(void* sender, void* args) { ... }

void on_key_down(void* sender, void* _keys) {
    int keys = (int)_keys;
    if(keys & Keys::Select) {
        give_boost_action.execute(); // this will happen exactly once!      
    }
}
```

Observe that `OneTimeAction`s don't need to be registered to the Scene, they simply belong to the object. And you can even do cooler stuff like that:

```C++
class MyScene : public Scene {
    Player* player;
    OneTimeAction cast_action_on_player = OneTimeAction(&Player::increase_health, player);
}
```





