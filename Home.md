Welcome to the swag3d wiki!


##  [Patterns](//github.com/zanshi/swag3d/wiki/Patterns)

* [Game Loop](#game-loop)
* [Component](#component)
* [Update](#update)
* [Factory](#factory)


### Game Loop ###

* [Game Programming Patterns](http://gameprogrammingpatterns.com/game-loop.html)
* [Gafferon Games](http://gafferongames.com/game-physics/fix-your-timestep/)


**Code examples**

```c++
const int TICKS_PER_SECOND = 25; 
const int SKIP_TICKS = 1000 / TICKS_PER_SECOND;
const int MAX_FRAMESKIP = 5;

DWORD next_game_tick = GetTickCount();
int loops;
float interpolation;

bool game_is_running = true;
while (game_is_running) {

    loops = 0;
    while (GetTickCount() > next_game_tick && loops < MAX_FRAMESKIP) {
        update_game();

        next_game_tick += SKIP_TICKS;
        loops++;
    }   

    interpolation = float(GetTickCount() + SKIP_TICKS - next_game_tick)
        / float(SKIP_TICKS);
    display_game(interpolation);
}

```

```c++
double t = 0.0;
double dt = 0.01; 
double currentTime = hires_time_in_seconds();
double accumulator = 0.0;
State previous;     
State current;          
while (!quit) {             
    double newTime = time();
    double frameTime = newTime - currentTime;
    if (frameTime > 0.25) frameTime = 0.25;
    currentTime = newTime;
    accumulator += frameTime;
    while (accumulator >= dt) {
        previousState = currentState;
        integrate(currentState, t, dt);
        t += dt;
        accumulator -= dt;
    }
    const double alpha = accumulator / dt;
    State state = currentState * alpha + previousState * (1.0 - alpha);
    render(state);
} 

```

```c++
while (!gameOver) {
    // Process AI. 
    for (int i = 0; i < numEntities; i++) { 
        aiComponents[i].update();       
    }                                           

    // Update physics.                                  
    for (int i = 0; i < numEntities; i++) {                     
        physicsComponents[i].update();                                          
    }                                                                                   

    // Draw to screen.                                                                          
    for (int i = 0; i < numEntities; i++) {
        renderComponents[i].render();                                                                   
    } 
    // Other game loop machinery for timing...
}
```

### Component ###

* [Game Programming Patterns](http://gameprogrammingpatterns.com/component.html)

**Code examples**

```c++
class GameObject {
public:
    int velocity;
    int x, y;

    GameObject(InputComponent *input,
               PhysicsComponent *physics,
               GraphicsComponent *graphics)
            : input_(input),
              physics_(physics),
              graphics_(graphics) { }

    void update(World &world, Graphics &graphics) {
        input_->update(*this);
        physics_->update(*this, world);
        graphics_->update(*this, graphics);
    }

private:
    InputComponent *input_;
    PhysicsComponent *physics_;
    GraphicsComponent *graphics_;
};

```


### Update ###




### Factory ###

```c++
GameObject *createBjorn() {
    return new GameObject(new PlayerInputComponent(),
            new BjornPhysicsComponent(),
            new BjornGraphicsComponent());
}
```

***

## Physics

* [Gafferon Games](http://gafferongames.com/game-physics/physics-in-3d/)