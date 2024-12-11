A PipelineDefinition describes how to construct an Aiko Pipeline(Actor), which is a [data-flow programming](https://en.wikipedia.org/wiki/Dataflow_programming) graph ... consisting of PipelineElements(Actor).

                                            /--> <pipeline_element_1> --\
    <pipeline> ::=  <pipeline_element_0> -->                             +--> <pipeline_element_3>
                                            \--> <pipeline_element_2> --/

# Pipeline Definition format

The format is specified by [main/pipeline.py:PIPELINE_DEFINITION_SCHEMA](https://github.com/search?q=repo%3Ageekscape/aiko_services%20PIPELINE_DEFINITION_SCHEMA&type=code)

# Pipeline Definition example

```
{
  "version": 0,
  "name":    "p_example",
  "runtime": "python",

  "graph": ["(PE_RandomIntegers PE_Add)"],

  "parameters": { "constant": 1},

  "elements": [
    { "name":   "PE_RandomIntegers",
      "input":  [{ "name": "random", "type": "int" }],
      "output": [{ "name": "random", "type": "int" }],
      "deploy": { "local": { "module": "aiko_services.examples.pipeline.elements" } }
    },
    { "name":   "PE_Add",
      "input":  [{ "name": "i", "type": "int" }],
      "output": [{ "name": "i", "type": "int" }],
      "deploy": { "local": { "module": "aiko_services.examples.pipeline.elements" } }
    }
  ]
}
```