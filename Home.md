![Endpoint F1 vs system size](https://raw.githubusercontent.com/wiki/knapejar/llm-microservice-ir-extraction/accuracy_vs_size.png)

Endpoint F1 vs system size on 11 systems: DeepSeek stays near 1.0 from 2 to 8,600 source files and GLM-Flash only drops on the largest one (Spinnaker 0.72), so the real dips come from routing conventions

## Where things are

- [Ground truth, scorer, benchmark pool](https://github.com/Arid-Nova/microservice-ir-ground-truth) (Arid-Nova members)
- [Viewer](https://knapejar.github.io/llm-microservice-ir-extraction/viewer/): ground truth vs. model runs, per system
- [Spinnaker](https://knapejar.github.io/llm-microservice-ir-extraction/spinnaker/): models and CIMET side by side, per service
- [Agentic extractor](https://github.com/knapejar/llm-microservice-ir-extraction/tree/main/experiment_02): how it works, results, output of every pool run
- [Per-file extractor and scorer](https://github.com/knapejar/llm-microservice-ir-extraction/tree/main/experiment_01)
