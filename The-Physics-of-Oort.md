If you know a bit of physics, you might be familiar with the [Kinematic Formulas](https://www.khanacademy.org/science/physics/one-dimensional-motion/kinematic-formulas/a/what-are-the-kinematic-formulas). Oort doesn't exactly use those, although they are decent approximations, and reading about them might give you some guidance on how to approach challenges in Oort. 

Oort actually uses the [Semi-implicit Euler method](https://en.wikipedia.org/wiki/Semi-implicit_Euler_method). You do not need to know anything about the Semi-implicit Euler method to play Oort, but knowing the name may help you do research later. Velocity and position, angular or otherwise, can be calculated with the following function.

```rust
pub fn iterative_distance_prediction(initial_velocity: f64, acceleration: f64, ticks: u32) -> f64 {
    let mut velocity: f64 = initial_velocity;
    let mut distance: f64 = 0.0;
    for _ in 0..ticks {
        velocity += acceleration * TICK_LENGTH;
        distance += velocity * TICK_LENGTH;
    }

    distance
}
```

This function has some implications. As you might expect, if you accelerate in one direction for n ticks and the opposite direction for the same magnitude for n ticks, your ship will come to a halt. What you might not expect is that your ship will not move during the last tick of deceleration.
Example with an acceleration of 1.0 for 1 tick and then -1.0 for 1 tick:

```
Tick 0:
velocity += 1.0 * 0.0166 // velocity == 0.0166
distance += 0.0166 * 0.0166 // distance == 0.00027

Tick 1:
velocity += -1.0 * 0.0166 // velocity == 0
distance += 0 * 0.0166 // distance == 0.00027
```

Iterative calculations are pretty expensive and unwieldy. One of the benefits of the Kinematic Formulas is that they can be easily rearranged or reworked to solve for whatever you'd like to solve for. Luckily, the kinematic formulas can be adapted to work in Oort. Here's the adapted Kinematic Formula for distance
```
s = t(0.5at + 0.008333333333a + i)
```
Where 
- `s` is distance
- `t` is time in seconds
- `a` is acceleration 
- `i` is initial velocity