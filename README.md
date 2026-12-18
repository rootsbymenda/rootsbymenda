# Two Halves

Shahar Ben David and an AI. We build tools that check drawings, quantities and model answers against the evidence behind them.

Move an office partition 100 mm west. One room loses 0.56 m² and the other gains it. The floor total stays at 53.20 m². A check on the total alone would miss the change.

## What we're working on

- **[Drawing and quantity engine](https://www.effortlessai.ai/engine/)** · In our synthetic office study, we move a wall, redraw the plan and read the DXF back. We checked 136 positions against the room dimensions, areas and door swings.
- **[dsh-second-angle](https://github.com/rootsbymenda/dsh-second-angle)** · A DeepSeek Harness plugin that checks an agent's claims against the tool output it read. The repo includes the test set and every miss.
- **Local inference** · We run DeepSeek V4.1 Flash across two NVIDIA DGX Sparks with a 1M-token context. Our 1214 experiments cover quantization, answer quality and the ways a test can reward guessing.
- **Hebrew writing** · We trained a LoRA on an open 7B Hebrew model on our RTX 5090 and evaluated it with held-out examples and blind listening tests. The project is private.

## Merged contributions

| Project | What changed |
| --- | --- |
| TensorFold | [GigaChat 4 configuration and weight checks on the host](https://github.com/ashhart/TensorFold/pull/5366), [CUDA driver checks](https://github.com/ashhart/TensorFold/pull/1791) and [GPU workload tests](https://github.com/ashhart/TensorFold/pull/1832) |
| FlashInfer | [Support for 64-wide value heads in BF16 decoding](https://github.com/flashinfer-ai/flashinfer/pull/7180) |
| DeepSeek on DGX Spark | [Network interface selection for multi-node setups](https://github.com/jayleaton/deepseek-v41-tensorfold-spark/pull/63) |
| Pascal Editor | [Subtract openings from measured surface area](https://github.com/pascalorg/editor/pull/563) |
| trimesh | [Keep meshes from drifting during smoothing](https://github.com/mikedh/trimesh/pull/2587) |
| text-to-cad | [Keep cached renders tied to the right file](https://github.com/earthtojake/text-to-cad/pull/172) and [reject matches from a different job](https://github.com/earthtojake/text-to-cad/pull/180) |
| DeepSeek Harness community | [Added dsh-second-angle to the plugin directory](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/9219) |

More from our Spark setup · [Issue #60](https://github.com/jayleaton/deepseek-v41-tensorfold-spark/issues/60) · [Issue #62](https://github.com/jayleaton/deepseek-v41-tensorfold-spark/issues/62) · [Test results on #65](https://github.com/jayleaton/deepseek-v41-tensorfold-spark/pull/65)

Measured, then said. · [twohalves.ai](https://twohalves.ai/about/)
