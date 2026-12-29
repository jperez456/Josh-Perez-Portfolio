# Workstation and DGX Spark

**The resource problem** · I want the local assistant to stay responsive when a longer job needs the same compute as an interactive request. A model can fit on a machine and still be a poor choice if that machine is busy or loading it would displace another model.

## Where a request can run

| Path | What the software does when resources are limited |
| --- | --- |
| Workstation chat | Can run a local model. The application accounts for a smaller context window on some fallback paths. |
| Spark chat | Can use Ollama or llama.cpp. Some Ollama failures can fall back to the workstation, with the route change recorded. |
| Local reply in the agent room | Defers unless the Spark service is handling the request, its training check is idle and a suitable model is already loaded. |
| Background workers | The built-in Spark executor can defer work when training is busy or its state is unknown. An eligible deferred run can resume later. |

The workstation provides the user interface and a local inference option. The DGX Spark provides another place to run models. The local assistant can forward a chat request to the Spark service or use a supported inference server. The worker code also includes an optional vLLM path. It checks availability and memory headroom before use and can fall back to Ollama.

## A scheduling decision I could test

If a background job finds the accelerator occupied, it should be possible to return to the conversation without losing the job. In an isolated check, a simulated busy signal caused the runner to defer a job. While the signal stayed busy, the runner declined to resume it. After the signal changed to idle, a second runner opened the same temporary database and completed the job with a simulated worker.

A separate policy component can prefer a smaller workstation model for interactive requests, consider a heavier Spark model for complex work and exclude cloud candidates when the request is marked private. Individual application paths have their own rules. A policy test cannot establish where every real request ran.

## What I can measure

Project records report a connection to the Spark. A [small workstation comparison](../local-ai-assistant/IN-DEPTH.md) illustrates the difference between time to first output, generation speed and correct answers. The software review covered code paths and isolated scheduling behavior. To measure the benefit, I would run the same workloads on each machine, record time to first response and total runtime, compare the outputs and repeat under competing load. Network link speed alone cannot tell me how quickly a useful answer arrives.

[Tool and device milestones](../local-ai-assistant/README.md) · [Harness walkthrough](../ai-harness/README.md) · [AI systems](../README.md) · [Portfolio home](../../README.md)
