For starters, let's get a taste of it:

```C++
#include <Astralbrew>
#include "blue_cat.asset.h"

using namespace Astralbrew;

class Scene1 : public GenericScene
{
private:    
    Sprite* blue_cat = create_sprite(new Sprite(SIZE_32x32));    
    
    int cat_front_anim;
    int cat_back_anim;
    int cat_left_anim;
    int cat_right_anim;
    
    void init_cat(Sprite* cat, const AssetData* cat_asset)
    {        
        int cat_front_0 = cat->add_frame(new ObjFrame(cat_asset, 0,0));
        int cat_front_1 = cat->add_frame(new ObjFrame(cat_asset, 1,0));
        int cat_front_2 = cat->add_frame(new ObjFrame(cat_asset, 2,0));
        
        int cat_back_0 = cat->add_frame(new ObjFrame(cat_asset, 0,1));
        int cat_back_1 = cat->add_frame(new ObjFrame(cat_asset, 1,1));
        int cat_back_2 = cat->add_frame(new ObjFrame(cat_asset, 2,1));
        
        int cat_left_0 = cat->add_frame(new ObjFrame(cat_asset, 0,2));
        int cat_left_1 = cat->add_frame(new ObjFrame(cat_asset, 1,2));
        int cat_left_2 = cat->add_frame(new ObjFrame(cat_asset, 2,2));
        
        int cat_right_0 = cat->add_frame(new ObjFrame(cat_asset, 0,3));
        int cat_right_1 = cat->add_frame(new ObjFrame(cat_asset, 1,3));
        int cat_right_2 = cat->add_frame(new ObjFrame(cat_asset, 2,3));
        
        cat_front_anim = cat->get_visual()->add_frameset(cat_front_0, cat_front_1, cat_front_2, ObjVisual::FRAMESET_END);
        cat_back_anim  = cat->get_visual()->add_frameset(cat_back_0, cat_back_1, cat_back_2, ObjVisual::FRAMESET_END);
        cat_left_anim  = cat->get_visual()->add_frameset(cat_left_0, cat_left_1, cat_left_2, ObjVisual::FRAMESET_END);
        cat_right_anim = cat->get_visual()->add_frameset(cat_right_0, cat_right_1, cat_right_2, ObjVisual::FRAMESET_END);
        cat->get_visual()->set_animation_ticks(10);
        cat->get_visual()->set_animation(cat_front_anim);                        
        
        cat->set_anchor(128,128);
        cat->set_position(120, 80);
        
        cat->update_position();
        cat->update_visual();
    }
public:
    void init() override
    {
        GenericScene::init();
        init_cat(blue_cat, &ROA_blue_cat);
        key_held.add_event(&Scene1::on_key_held, this);
    }            
    
    void on_key_held(void* sender, void* args)
    {
        int keys = (int)args;
        if(keys & Keys::Left)
        {            
            blue_cat->move(-1,0);        
            blue_cat->get_visual()->set_animation(cat_left_anim);                        
        }
        else if(keys & Keys::Right)
        {            
            blue_cat->move(1,0);        
            blue_cat->get_visual()->set_animation(cat_right_anim);                        
        }
        else if(keys & Keys::Down)
        {            
            blue_cat->move(0,1);            
            blue_cat->get_visual()->set_animation(cat_front_anim);                        
        }
        else if(keys & Keys::Up)
        {        
            blue_cat->move(0,-1);        
            blue_cat->get_visual()->set_animation(cat_back_anim);                        
        }
    }
};

astral_launch(Scene1);
```

## Declaring a sprite

```C++
Sprite* blue_cat = create_sprite(new Sprite(SIZE_32x32));    
```

The `create_sprite` method makes the scene register the sprite and automatically handle it. We are also implying that the sprite size is 32x32px, even though we don't fully initialize it yet.

## Frames & Animation

```C++
// specify the asset, the row and the column of the frame
int cat_front_0 = cat->add_frame(new ObjFrame(cat_asset, 0,0)); 
```

Each sprite has a collection of frames, which are basically rectangular portions of assets. This allows us to convert "spritesheets"-like assets into individual frames.
<p align="center"><img src="https://user-images.githubusercontent.com/70803115/218335172-3c086bd9-0023-4a0b-bebf-4e072d8a48bf.png"></img></p>
<p align="center"><i>"Blue cat" spritesheet</i></p>

The `add_frame` method returns a frame id that can be eventually used in creating **framesets**.
A frameset is a collection of frames that can be played in an animated loop.

```C++
// Here we define the cat's front walking animation consisting of frames cat_front_0, cat_front_1, and cat_front_2
cat_front_anim = cat->get_visual()->add_frameset(cat_front_0, cat_front_1, cat_front_2, ObjVisual::FRAMESET_END);
```

The `add_frameset` method has a variable number of parameters which represent the frame id's included in the frameset, but it should end with the `FRAMESET_END` flag to mark the end of the sequence. It returns an _animation id_ which we can use to play that sprite animation:

```C++
if(keys & Keys::Down)
{			
    blue_cat->move(0,1);			
    blue_cat->get_visual()->set_animation(cat_front_anim); // <-- set the current animation track				
}
```

A key element when working with sprites lies in the `*.asset` files:

_blue\_cat.asset_
```
-tiles -8bpp -mw4 -mh4
```

The `-mw4` and `-mh4` flags are the _metatile width_ and _height_ flags. A metatile is a rectangle of 8x8px tiles which is treated as a single unit. In our case, the cat is 32x32px size so it fits into a 4x4 metatile. The asset image is then split into a grid of 4x4 metatiles and thus the frame at row 1, column 0 correctly refers to the metatile starting at x=0px, y=32px which mathches the second frame of cat's front animation. 

**If your sprite rendering is messy or doesn't show anything at all, check the metatile flags in the `.asset` file!**


<p align="center"><img src="https://user-images.githubusercontent.com/70803115/218334689-83a995af-0726-45d3-a800-ca495deff7ea.gif"></img></p>
<p align="center"><i>Blue cat walking</i></p>

Now that you've learned how to use sprites, you can make your very first game in Astralbrew with only what you've learned so far!

A bitmap as a wallpaper and some animated characters are some minimum requirements for a cosy game experience.

The stuff that follows imply usage of specialized tools that are still in development, so they are subject to unexpected changes until they reach their mature form.
