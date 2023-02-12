Every good journey begins with some sort of "Hello world!". This is the Astralbrew way to say these magic words capable of opening up whole new dimensions for us:

```C++
/* Example Hello World! code */
#include <Astralbrew>
using namespace Astralbrew;

class MainScene : public ConsoleScene
{
    void init() override
    {
        ConsoleScene::init();
        out << set_cursor(10, 9) << "Hello world!";
    }    
};

astral_launch(MainScene)
```
If you haven't read about the [Scenes](https://github.com/Astralbrew/Tutorial/wiki/Engine-execution-flow-explained) and how to they work, please do so in order to better understand the code above. 

<p align="center"><img src="https://user-images.githubusercontent.com/70803115/218326054-554b47f4-21cc-48ad-b14f-50da777b03cb.png"></img></p>
<p align="center"><i>I need to fix the 8x8 font!</i></p>

Moreover, you can get as playful as you want:

```C++
clear(Colors::Black);	
out << set_cursor(5, 9)
    << bg_color(Colors::Red)   << fg_color(Colors::Yellow) << "This text "
    << bg_color(Colors::Green) << fg_color(Colors::White) << "is colored!";
```

<p align="center"><img src="https://user-images.githubusercontent.com/70803115/218326647-68975aa5-8657-4f47-9776-042bb53e4600.png"></img></p>
<p align="center"><i>Console colors are way easier than on Windows!</i></p>

So... if you've come this far, congratulations! Now you know GBA programming. You can stop right here [for your mental health's sake :) ]. Go and impress your friends with what you've just learned!

Alright, jokes aside :)) You're more than welcome to continue reading this wiki, and I'm grateful for your time and patience.

Maybe you're thinking that in game development, console i/o doesn't quite have its place (unless you just wanna do it for art reasoning or for memes). 
However, a terminal-like screen is a nice fit when it comes to displaying error messages. And Astralbrew makes this fact a priority. 

You might see your game suddenly bumping into ConsoleScenes or screaming with logs whenever something ever gets wrong. They'll most surely annoy you, but remember that, in fact, they are protecting you from a very very very real catastrophical mess. You see, when you're testing a fresh GBA build, and the emulator is kind enough to warn you about any errors appearing in the run, you'll be greeted with some weird cold-hearted messages like "undefined opcode", "invalid or mirrored address", "bad i/o", "8-bit write to vram" (should I keep naming them?). 

_So what in the world is happening then? I'm making a game about flowers and trees and cute foxes, what is an _opcode_ and what does it want from me???_ Calm down, take a deep breath, I'll explain. Usually, when an error pops up, it clearly means that something's wring (obviously). But it is not _that_ wrong. It's just the fact that the machine/emulator/cpu does not know how to explain it to you _in a better way_. In the most cases any scary error is caused by a memory allocation/accessing problem. A list is not large enough to fit all its elements, or a variable hasn't been initialized. 

Solving this type of bugs has become a chore for plenty of those who program more sophisticated systems like your laptop. But you know why? It's because when something _bad_ happens, the operating system knows to pinpoint the problem for you. Just like Visual Studio literally showing a colored line of code (among thousands of their kind) with a message attached to it that sounds like "Hey, this thingy right here is null, and we're trying to extract some information from it. Please be more careful with it!". This is _why_ we don't give too much thought about errors (or about some of them, at least). 

On the other hand, the GBA is not that nice with us. It says "You messed up, good luck finding the issue you foolish human who doesn't speak opcodes". Astralbrew is trying its best to come in handy and fix a bunch of these problems for you to focus on more relevant stuff. At the moment of writing we can't exactly show the exact line and variables that caused an error, but you will be met with a more precise message like "Index out of range" or "<Resource name here...> is null". Therefore, you may think "Well yeah, I'm trying to get the 11th element out of a vector of length 10, that's indeed why...". 

For the record, this wiki will make you aware of other usual mistakes that may lead to different kind of errors, just to make the life easier for whoever encounters them. Even though errors may need a special section just for them (and they'll indeed have), I decided to left in the "Hello world" article in order for everyone to be prepared to meet them.

Still want to continue? Check this: [Graphics were never that easy](https://github.com/Astralbrew/Tutorial/wiki/Graphics-were-never-that-easy)
