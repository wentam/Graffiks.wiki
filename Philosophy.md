The current graffiks codebase may or may not fully represent this philosophy. This is simply the goal.

#### A game engine and a graphics engine should be separate things

Most game engines implement graphics, input, sound, and other things in one big project. This is very inflexible, and is re-inventing the wheel.

By having a separate graphics engine, the user gains several things:
* The user doesn't need to be tied to a large SDK if they don't want to be. They can use a graphics engine directly.
* The user can choose which input/sound/physics/other libraries they want to use. There is no perfect library and there will always be pros/cons to each
* A graphics engine can easily be used for non-game things without sifting through unwanted features

Note that this does not mean a full-blown game engine with a GUI SDK should not exist. It just means that a game engine should use a separate graphics engine. Maybe even interchangeable graphics engines.

#### Performance > ease of use
One of the big limiters of how games/other graphical applications look is how many polygons can be rendered, how many lights can be simulated, what resolution textures can be used -- performance things.

A graphics engine needs to be fast. Often, there are situations where you could sacrifice a bit of performance for making the engine simpler to use. In these situations, the answer is always to go with the fast way.

If there needs to be a graphics library that's easier to use, it should be built as an abstraction above the fast, lower level engine. That way, A very intensive game has the fast engine as an option to squeeze out more polygons.

#### Should not require lower level knowledge to use.
As important as performance is, it's also important to have a clear abstraction above opengl and graphics hardware.

A user should not need any knowledge of how opengl/directx/graphics drivers/gpus work in order to write a working program. A user should also not need any of that knowledge to write fast code.

An example: The engine should decide the optimal draw order of objects. Not the user.


####Flexibility

A graphics engine should be flexible. Because a graphics engine can be used for more than games, the engine needs to be able support a very wide range of features.

Multiple renderers, multiple backing apis, not being locked to the usual init/update/done flow of games, and custom shaders are all examples of this.

####Cross platform
Our theoretical engine already has multiple graphics APIs and multiple renderers. Having those things bring us the majority of the way to making a cross platform engine. A graphics engine should support all major platforms.

####Optionally compiled features
As many features as possible should be able to be disabled with compiler flags to reduce binary size for lightweight applications.
