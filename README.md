# 🐍 Snake

*A classic Snake, rebuilt pixel by pixel to learn how a game loop works.*

![C#](https://img.shields.io/badge/C%23-.NET%20Framework%204.8-239120?logo=csharp&logoColor=white)
![Library](https://img.shields.io/badge/Graphics-Aiv.Draw-blue)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

![Gameplay preview](https://github.com/user-attachments/assets/52a521dd-139a-4e3b-8753-aaad70f5d4b5)<br/>
*The snake growing on a 30px grid, with the pixel-rain effect that triggers after crossing a multiple of 10 points.*

## 🔎 overview/

This is a classic Snake, written from scratch in C# on top of `Aiv.Draw`, a bare-bones educational graphics library that hands you a raw bitmap and nothing else. There is one twist on the classic formula: every 10 points, the screen gets a short shower of falling pixels, as a small celebration and warning.

- **Why:** I built it in November 2022, during my first year at AIV (Accademia Italiana Videogiochi), to put into practice what I had just learned: variables, loops, arrays, basic OOP, and how a game loop ties input, update and draw together every frame.
- **What I learned:**
  - How to write an "input → update → draw" loop, my first one, with no engine underneath.
  - Working directly on a raw pixel buffer forced me to understand things like alpha blending and grid alignment, with no framework to handle them for me.
  - How fast "quick and simple" code turns into something hard to extend. That first look still shapes how I approach architecture today.
- **Status:** Complete and not maintained. It's a learning exercise from two months into the course.

## 🕹️ functional/

### Quick start

**Requirements**

- Windows (Aiv.Draw targets `net48`)
- Visual Studio (or any IDE that can restore NuGet packages and build .NET Framework console apps)

**Setup**

1. Clone the repo: `git clone https://github.com/Manu2402/Snake.git`
2. Open `Snake/Snake.sln` in Visual Studio.
3. Let NuGet restore `Aiv.Draw` (declared in `packages.config`).
4. Build and run. A console window (instructions and final score) and a game window (855×855) open side by side.

There is no playable build, so you need to build it from source.

### Usage

Move with `W` `A` `S` `D` (Up, Left, Down, Right). There is no diagonal movement and no pause: this is Snake in its purest, least forgiving form.

### Configuration

Nothing is exposed. Window size, grid size, tick rate and rain trigger (every 10 points) are all hardcoded constants in the source.

### Tech stack

C#, .NET Framework 4.8, [Aiv.Draw](https://www.nuget.org/packages/Aiv.Draw) 1.0.1 (NuGet)

## ⚙️ technical/

### Architecture

Everything runs off a set of static "manager" classes that double as global state: `Game`, `Gfx`, `Timer`, `Score`, `RandomGenerator` and `ColorsFactory`. `Game` owns the loop (input → timer tick → update → collision checks → draw), all inside a single `while (Gfx.Window.IsOpened)` in `Game.Play()`. There is no scene graph, no component system and no abstraction layer between "game" and "rendering". `Gfx` writes directly into `Window.Bitmap`, the raw RGB byte array that Aiv.Draw exposes, and every drawable object (`Pixel`, `SnakeRect`, sprites) calls into `Gfx` to stamp itself onto that buffer each frame.

Movement is grid-based, with no physics involved: everything snaps to a fixed 30px cell. The snake's head reads directional input (`SnakeRect.CheckInput`), and on the next tick each body piece inherits the *previous* piece's last direction (`PrevCharPressed`). This manual follow-the-leader chain, used in place of a position-history buffer, is the classic naive way to implement a snake body.

### Key algorithms & data structures

- **Fixed-size snake body:** `SnakeBody.Snake` is a pre-allocated `SnakeRect[784]` (a 29×29 grid's worth of cells). The array is sized up front for the theoretical maximum length and filled in as the snake eats, so no growable list is needed.
- **Rejection-sampling apple spawn:** `Apple.Update()` picks random coordinates in a `do...while` loop until they land inside the play field on a valid grid intersection (multiples of 15 but not 30, to center the sprite inside a cell).
- **Manual sprite alpha blending:** Aiv.Draw has no built-in compositing. `Gfx.DrawSprite` reads each sprite pixel's RGBA, computes the alpha percentage by hand and blends it channel by channel with whatever is already in the window's bitmap.
- **Grid-equality collision detection:** Collisions (snake ↔ apple, snake ↔ itself) are plain float equality checks on grid-aligned coordinates, with no tolerance or bounding-box math anywhere. This works *only* because every position snaps to the 30px grid.
- **Custom decoupled timer:** `Timer` runs on `DeltaTime` but only flips an `alarm` flag every 0.5s, which decouples the snake's movement tick from the render frame rate.
- **Particle-style rain effect:** `Rain` recycles a pool of 420 pixels with an `IsAlive` flag. Pixels fall with a randomized velocity and go back to the top once they leave the screen, which makes it a small, self-contained particle system with no pooling framework behind it.

### Design decisions

**Fixed array vs. dynamic structure for the snake body**

- **Options:** Give the snake body a proper dynamic structure (a `List<SnakeRect>` or a linked list of positions), or a fixed, pre-sized array.
- **Choice:** I went with the fixed `SnakeRect[784]`, sized for the maximum possible length on the grid. A counter (`counterPieces`) grows into it, so nothing is resized at runtime. I hadn't covered dynamic collections yet at that point in the course, and I wanted to practice arrays and manual indexing more than write the "correct" solution.
- **Cost:** It's wasteful and inflexible.

### Testing

There are no automated tests, since the project predates that habit for me. I debugged it live with Visual Studio's debugger, stepping through the grid math and the collision checks pixel by pixel.

### What I'd change

Today I would reverse the fixed-array decision immediately. I left it in because it shows where I was at the time.

## License & credits

Released under the [MIT License](LICENSE).
