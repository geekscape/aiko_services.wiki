**Design notes ... [WIP: PipelineDefinition](https://github.com/geekscape/aiko_services/wiki/WIP:-PipelineDefinition)**

A PipelineDefinition describes how to construct an Aiko Services Pipeline, which is a [data-flow programming](https://en.wikipedia.org/wiki/Dataflow_programming) graph ... consisting of PipelineElements.

                                            /--> <pipeline_element_1> --\
    <pipeline> ::=  <pipeline_element_0> -->                             +--> <pipeline_element_3>
                                            \--> <pipeline_element_2> --/

The `aiko_pipeline` command uses the PipelineDefinition as part of creating a running Pipeline

    aiko_pipeline create <pipeline_definition> <optional_parameters>

# Pipeline Definition schema

The schema is specified by [main/pipeline.py:PIPELINE_DEFINITION_SCHEMA](https://github.com/search?q=repo%3Ageekscape/aiko_services%20PIPELINE_DEFINITION_SCHEMA&type=code)

# Pipeline Definition example

- Run `aiko_pipeline create pipeline_example.json --stream 1`
- See [examples/pipeline/pipeline_example.json](https://github.com/geekscape/aiko_services/blob/master/src/aiko_services/examples/pipeline/pipeline_example.json)
- See [examples/pipeline/elements.py](https://github.com/geekscape/aiko_services/blob/master/src/aiko_services/examples/pipeline/elements.py)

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