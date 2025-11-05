This is the roadmap for the tool.

```mermaid
graph LR
A[Research phase] -->B[First testing]
    B --> C{Succeeded?}
    C -->|yes| D[Implementation of new technologies]
    D --> E
    C -->|no| E[Implementation of new features]
```

## Research phase

First and foremost, the field of parallelization and potential GUI development with Qt needs to be researched.

## First testing

The first tests should be conducted when the research is coming to a conclusion - meaning, is it sufficient? Does it work as intended? What was wrongly understood and needs better understanding?

## Implementation phase

If the parallelization works is in the testing phase, we go over to the implementation of the already existing CPU based ray tracing approach. Then, new features can be added to the whole newly implemented setup 

### New technologies
* OptiX seems promising as an interface for GPU - accelerated code execution. 

### New features
* New telescope designs
* New tool features for altering the simulation during runtime.
