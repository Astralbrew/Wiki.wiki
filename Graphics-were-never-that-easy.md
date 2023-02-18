Now we will learn how to display an image on the tiny GBA screen. 

Just for the impact, I'll show the classic way to do that:

```C++
#include <gba.h>

#include "my_bitmap.h"

int main() {
    irqInit();
    SetMode(MODE_4 | BG2_ON);   
    dmaCopy(my_bitmapPal, BG_PALETTE, my_bitmapPalLen);
    dmaCopy(my_bitmapBitmap, BG_PALETTE, my_bitmapBitmapLen);
    while(1) VBlankIntrWait();
    return 0;
}
```

Is it confusing? That's the idea. Because you can hardly appreciate tools that make your life easier unless you experiment the hard bare-bones method first.

How about this?

```C++
#include <Astralbrew>
using namespace Astralbrew;

#include "my_bitmap.asset.h"

class MainScene : public GenericScene
{
    MapInfo* bitmap = require_map(&ROA_my_bitmap);
};

astral_launch(MainScene)
```

At least, you know that my_bitmap is an _asset_ and that we're somehow telling the scene that it needs to load it. _How does it do that? - It's not my business._ You will no longer see some `irqInit` and other frightening accumulations of letters and symbols. If you're curious about the above mentioned "Mandarin" words, take it easy as you'll learn everything gradually. You'll maybe ask _"how did the X thing happen under the hood?"_ and find your answer with the help of your loyal assistant [GBATEK](https://problemkaputt.de/gbatek.htm). As a matter of fact, a better understanding of the hardware and implicitely the engine makes you a better developer, right? But if you're a fellow beginner, you should take it as granted in the first place that Astralbrew will automatically load that bitmap for you so you needn't worry about any extraterrestrial phylosophy.

<p align="center"><img src="https://user-images.githubusercontent.com/70803115/218329889-38f4c46d-82cb-43a6-9b3c-f2bce4191b8c.png"></img></p>
<p align="center"><i>EsoDev logo bitmap displayed on no$gba</i></p>

Now, in fact there _is_ some thing you need to take into account. How do I "put" the image into my code? And what is that "my_bitmap.h"?

Alright, let me introduce you to the simplified **Astralbrew project structure**:

```
ProjectName/
╠═  assets/
║   ╠═  asset1.asset
║   ╚═  asset1.png
╠═  source/
║   ╚═  scene.cpp
╠═  tilesets/
║   ╚═  tileset1.tileset
╠═  tilemaps/
║   ╚═  tilemap1.tilemap
╚═  Makefile
```

There are some very-specifically named folders that organize your game data. Please note that each resource type has some kind of prefix associated in order to avoid confusion (what if a tilemap and tileset are both named _Suzuha_?).

|Resource type| Prefix | Description     |
|-------------|--------|-----------------|
| Asset       | `ROA_` | **R**ead-**O**nly **A**sset |
| Tileset     | `ROT_` | **R**ead-**O**nly **T**ileset |
| Tilemap     | `ROM_` | **R**ead-**O**nly Tile**m**ap |

You'll observe a kind of obsession with naming all the resources "Read-Only". This is because Astralbrew has evolved in parallel with [a similar DS engine](https://github.com/DS-Creator-Dev) I was working on (shout-out to [Kenyon Bowers](https://github.com/orgs/DS-Creator-Dev/people/kenyonbwrs)). Since on the DS those 4MB RAM are shared between code, assets and working space, it _did_ matter whether a thing was _read-only_ in order not to accidentally write over it. With that in mind, GBA already stores its resources in a _Read-Only Memory_, but I kept the tradition of making this fact as clear as possible in code. 

Anyway...

- An **Asset** is basically an image (a PNG one, specifically). That's it. You may observe some `*.asset` file next to it. That contains information about _how_ to render a certain image. The GBA can display graphics in two main modes: tiles (where the whole is split in 8px by 8px squares individually stored in memory and reassembled to produce the entire image on the screen) or bitmap (where pixels are stored diretly as they are). An image can also be of a certain bit depth: 4-bit (it is composed only of 16 paletted colors), 8-bit (256 color), or 16-bit ("true color", 32768 colors). Well, the role of the `*.asset` files is to decide this type of things for their attached assets. If no `*.asset` file is found next to a PNG, that image will be interpreted as an 8-bit bitmap by default. Knowing what to write into an `*.asset` file is _the very least_ you need to know in order to do a handful of cool things on the GBA. The `*.asset` files are similar in concept to the ones [grit](https://www.coranac.com/man/grit/html/grit.htm) uses to convert images to binary form, but they are highly simplified in an attempt to make them more user-friendly. Astralbrew dares to do a little bit more than grit by also storing format options along with the assets' binaries, so that they can be easily automated afterwards. Thanks to this feature you don't have to manually write ugly `dmaCopy`-es anymore - see the top of this page. 
- A **Tileset** is an association between a tiled asset and the possibility to treat each of its tiles individually. Also, you can stack some tiles on top of each other to make animated tiles. A "drawback" of the tileset is that it (currently) only uses 4bpp tiles (16 colors) for performance reasons, but with some clever use of graphics we can make this limitation almost unnoticeable.
- A **Tilemap** uses tiles from different tilesets to create a final picture. The advantage of the tilemap is that it is dynamically rendered so its size can surpass the limits of the hardware backgrounds (which get up to 512x512px).

## But how about my_bitmap?

The project structure looks as follows:

```
BitmapDisplayExample/
╠═  assets/
║   ╚═  my_bitmap.png
╠═  source/
║   ╚═  main_scene.cpp
╚═  Makefile
```

Note that `my_bitmap.png` does not have any `my_bitmap.asset` file attached. Remember what I said? A PNG image with no `*.asset` file becomes an 8-bit bitmap in the GBA world. At build time, `my_bitmap.png` is converted into its binary form, and we're given access to it through a header file. This is how `my_bitmap.h` is born (and why we include it into our code). Basically, this header file contains the declaration of the resource, (we're naming it together) `ROA_my_bitmap`:

```C++
// Snapshot from "my_bitmap.h"
extern const Astralbrew::AssetData ROA_my_bitmap;
```

You'll have to access the resource via a pointer (hence the ampersand (&) before the name):

```C++
MapInfo* map = require_map(&ROA_my_bitmap);
```

This is basically telling Astralbrew _"Here is my image, I want to see it on the screen"_. Please note that I didn't said "require_bitmap" or "require_8bit_bitmap". That's because `require_map` accepts _any_ asset and tries to load it according to its format and configurations. There is an overload of this function that lets you specify the background id you want to load the image to, but that's a story for another time. 

Now let's focus a bit on the `require` part of the function name. Why not _load_?? This is because Astralbrew **doesn't load your resources on the spot**. Remember, that's an automated tool that tries to fulfill any wish you are expressing to it. For this to happen, it should have a picture of _the entire scenery_ before starting its work. We don't want it to say "ooops, I already allocated the video memory needed for asset X to another asset you told me earlier about". That would be annoying. If Astralbrew knows your _entire_ wishlist for your scene's design, it can make a better decision regarding resource allocation. 

Now, please remember that

<p align="center"><b>Not everything you want is possible on the GBA.</b></p>

First of all, you can't load two or more bitmaps unless you convert them to tiled backgrounds. 

Also, while an entire work of struggle is hidden to you, please note that it has its limits and sometimes may fail. Even if you don't manage the background palette _yourself_, be aware that you're limited to 256 color _overall_, so don't attempt to load 4 assets with 100 different colors each and expect it to work... It's physically impossible. Astralbrew tries to optimize things as much as it can, for example if color Red is used by more than one asset, they would share the same palette entry for that color. If you run (and you'll run) into a "palette/vram/memory full" issue, the solution is to give up on some of your expectations and try something more simple that luckily fits into the available resources. _Oooor, derive from the Scene base class and make your own badass scene that deals better with the problem; custom implementations can be useful sometimes._

Some tips to approach memory shortages:
- reduce the number of colors of your assets. There are tools online that let you make an image use only 64 colors or any magic number you can imagine. Activate dithering and you wouldn't tell the difference between the original and the paletted one. A crazy but efficient solution is to compile your asset with the `-4bpp` flag reducing it to only 16 colors.
- keep an eye on empty space. If your asset has an 8 pixel wide transparent border, that's unwisely used space, especially for sprites, because each transparent tile will be allocated separated in the GBA's video memory and... do nothing but eat your VRAM. - unless of course, you have your reasons and want to paint them dynamically or something
- Analyze your background sizes. Do you really need a 512x512px background to display 5 static status icons over your map? Can you toss the background and convert the icons to sprites to save at least 8KB of background memory? Trust me, you can fit a looot in there :))

