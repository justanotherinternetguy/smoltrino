# smoltrino

inspired by neutrino-2's release i decided to compress neutrino even further and optimize my own inference engine.

introducing smoltrino, achieving an intelligence density of 21.6 points per GB, where Neutrino-2 reaches 17.3.

smoltrino is an even smaller compression of Neutrino-2 with a file size of 3.77GB, 18.65B weights (17.67B active), and scores just as well on benchmarks. i re-benchmark Neutrino-2 on my hardware as well to (hopefully) keep things as fair as possible. full writeup: [internetguy.dev/smoltrino.html](https://internetguy.dev/smoltrino.html)


## highlights

| correct answers, % | smoltrino, 3.77 GB | Neutrino-2, 4.80 GB |
|---|---|---|
| MMLU-Pro, 300 questions | **79.3** | 78.7 |
| Global-MMLU, 240 questions | **75.8** | 75.4 |
| IFEval, 150 questions | **93.3** | 92.7 |
| TriviaQA, 150 questions | 45.3 | **46.0** |
| MATH-500, 100 questions | 95.0 | **98.0** |
| HumanEval+, 100 questions | 89.0 | **92.0** |
| BFCL, 200 questions | 93.5 | **96.5** |
| **average** | 81.6 | **82.8** |
| **points per GB** | **21.6** | 17.3 |

- **speed:** on an RTX 5070, a consumer graphics card, smoltrino runs at 139.4 tokens per second sustained, with single steps hitting 145.1. Neutrino-2 reaches 138.8 on the same card, with single steps at 142.5.
- **memory:** smoltrino peaks at 4.72 GB while writing, where Neutrino-2 takes 5.77 GB in the same engine.
- **what was changed:** much of the optimization comes from trimming experts from neutrino-2. i remove 34.4% of all expert units (685 of 3,072 experts are removed completely). 15.5% of the units inside the surviving experts are trimmed. there is no retraining and the weights that stay are bit-for-bit the same.

the benchmarks are fixed subsets, so don't compare them with published scores. they ran in Fermion's engine (0.3.24) on the original file with the removed parts switched off.

## how to run

the file only works with my own engine, [smolcore](https://github.com/justanotherinternetguy/smolcore). you need Linux, an NVIDIA card with about 6 GB of free memory and Python 3.11 or newer. i have only tested it on an RTX 5070.

```bash
python3 -m venv smol && source smol/bin/activate
pip install git+https://github.com/justanotherinternetguy/smolcore

hf download interwebguy/smoltrino --local-dir smoltrino
smolcore --model smoltrino/smoltrino.ncut3 --parallel 1
```

then open http://127.0.0.1:8000 or use any OpenAI client.

weights: [huggingface.co/interwebguy/smoltrino](https://huggingface.co/interwebguy/smoltrino). they are under the Fermion Community License 1.1, the same as Neutrino-2.
