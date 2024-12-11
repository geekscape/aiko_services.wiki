[PipelineDefinition reference page](https://github.com/geekscape/aiko_services/wiki/PipelineDefinition)

# Current design thoughts

# Future thoughts

- Part of the current Pipeline design / implementation (and similarly the PipelineDefinition) also applies to Actors or Services and should be refactored accordingly, e.g StateMachine ([TBC](https://www.allacronyms.com/TBC/To_Be_Completed)), Streams, Parameters and the Protocol (declaration of method signature inputs / outputs)
- Remove the need to define all the PipelineElements, by using [code reflection](https://en.wikipedia.org/wiki/Reflective_programming)
- Replace JSON with [S-Expressions](https://en.wikipedia.org/wiki/S-expression)