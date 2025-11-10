# NVIDIA's optiX library
## Basics
* OptiX implements a single-ray programming model with ray-generation, any-hit, closest-hit, miss and intersection programs. There are eight programs:
  1. Ray generation: **Entry point** for pipeline.
  2. Intersection: Implements an intersection test.
  3. Any hit: Called when a potential hit of a traced ray may be found.
  4. Closest hit: called when closest hit is found.
  5. Miss: no hit in the whole scene was found.
  6. Exception: If some error occurs during runtime.
  7. Direct callables: similar to a regular CUDA function call, callables are called immediately.
  8. Continuation callables: Not immediate but by the scheduler scheduled callables.

* Now, the ray-tracing pipeline consists of those 8 programs. The essence what is important for us may be:

```mermaid
stateDiagram
    direction LR
    [*] --> Ray_generation
    Ray_generation --> Scene_Traversal
    Scene_Traversal --> Closest_hit
    Closest_hit --> Callabe_(Direct/Continuation)
    Callabe_(Direct/Continuation) --> [*]
```
* A general program would then have those steps involved:
1. **Create scene** and corresponding acceleration structures
2. **Create the pipeline** of programs (see above) that should be invoked during a  ray tracing launch.
3. **Create a shader binding table** that contains the references of the programs so that the programs' parameters can be used to. Data formatting will be important here.
4. Launch device-side kernel with the threads by calling `optixTrace` so traversal and execution of the programs in the pipeline are happening.

