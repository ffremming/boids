# boids

A simple flocking simulation in Python using pygame, based on Craig Reynolds' boids model. Each boid steers using three local rules — **separation**, **alignment**, **cohesion** — plus a wander force that keeps motion organic.

![screenshot](screenshot.png)

## Requirements

- Python 3.10+
- [pygame](https://www.pygame.org/) 2.x

## Run

```bash
python3 -m venv .venv
.venv/bin/pip install pygame
.venv/bin/python boids.py
```

Close the window to quit.

## Tweaking

The behavior is controlled by constants at the top of [boids.py](boids.py):

| Constant | Purpose |
| --- | --- |
| `NUM_BOIDS` | Flock size |
| `SPEED` | Max speed per boid |
| `MAX_FORCE` | Cap on the magnitude of any steering force |
| `BOID_FRICTION` | Velocity damping each step |
| `SEPARATION` / `SEPARATION_RADIUS` | Push away from nearby flockmates |
| `ALIGNMENT` / `ALIGNMENT_RADIUS` | Match heading of neighbors |
| `COHESION` / `COHESION_RADIUS` | Steer toward the local centroid |
| `WANDER_RADIUS` | Size of the random wander circle |

Lower the radii or raise `SEPARATION` for tighter, less clumpy flocks; raise `COHESION` for denser swarms.
