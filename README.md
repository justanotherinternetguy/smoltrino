# smoltrino

inspired by neutrino-2's release we decided to compress neutrino even further and optimize our own inference engine.

introducing smoltrino, achieving an intelligence density of 21.6 points per GB, where Neutrino-2 reaches 17.3. that is because the file is smaller: the average score itself is a bit lower (81.6 % against 82.8 %).

smoltrino is an even smaller compression of Neutrino-2 with a file size of 3.77GB, 18.65B weights (17.67B active), and scores close to it on most benchmarks. on MMLU-Pro it is 3 points behind. we re-benchmark Neutrino-2 on our hardware as well to (hopefully) keep things as fair as possible. full writeup: [therodentcompany.org/smoltrino](https://therodentcompany.org/smoltrino/)


## highlights

| correct answers, % | smoltrino, 3.77 GB | Neutrino-2, 4.80 GB |
|---|---|---|
| MMLU-Pro, 300 questions (1,500 below) | 79.3 | 78.7 |
| Global-MMLU, 240 questions | **75.8** | 75.4 |
| IFEval, 150 questions | **93.3** | 92.7 |
| TriviaQA, 150 questions | 45.3 | **46.0** |
| MATH-500, 100 questions | 95.0 | **98.0** |
| HumanEval+, 100 questions | 89.0 | **92.0** |
| BFCL, 200 questions | 93.5 | **96.5** |
| **average** | 81.6 | **82.8** |
| **points per GB** | **21.6** | 17.3 |

- **reading test:** on 2,000 questions from MuSiQue, where the answer has to be put together from several paragraphs (or refused, if it isn't in there), smoltrino gets 1,369 right and Neutrino-2 gets 1,368. that is 68.45 % against 68.40 %, so no loss shown there.
- **speed:** on an RTX 5070, a consumer graphics card, smoltrino (in smolcore 0.4.0) runs at 139.4 tokens per second sustained, with single steps hitting 145.1. Neutrino-2 reaches 138.8 on the same card, with single steps at 142.5.
- **memory:** smoltrino peaks at 4.72 GB while writing short chats, where Neutrino-2 takes 5.77 GB in the same engine (smolcore 0.4.0).
- **what was changed:** much of the optimization comes from trimming experts from neutrino-2. we remove 34.4% of all expert units (685 of 3,072 experts are removed completely). 15.5% of the units inside the surviving experts are trimmed. there is no retraining and the weights that stay are bit-for-bit the same.

**bigger exams (added december 30):** we ran both models again on longer question lists, with up to 30,000 tokens of thinking:

| correct answers, % | questions | smoltrino, 3.77 GB | Neutrino-2, 4.80 GB |
|---|---|---|---|
| MMLU-Pro | 1,500 | 75.5 | **78.5** |
| MATH-500 | 500 | 94.6 | **95.8** |
| IFEval | 541 | **91.5** | 90.8 |
| MGSM, 11 languages | 2,750 | 89.3 | **90.0** |
| GSM8K | 1,319 | 95.9 | 95.9 |
| GPQA-Diamond, 198 questions in two orders | 396 | 66.7 | **67.7** |

the MMLU-Pro gap is a real loss (108 questions lost, 63 gained, p = 0.0007). the 300 questions in the first table were too few to show it. the other gaps are small enough to be chance. some of the MATH and IFEval questions here also helped us compare earlier cuts, and GSM8K training questions helped choose what to cut. the texts we used to choose what to cut also hold 108 other MMLU-Pro questions, two of them very close to questions we tested, so this may help smoltrino a little there.

**all smaller exams together:** the first table, a bigger tool call test (400 questions) and one with long documents (45) make 1,685 questions. smoltrino gets 1,387 right and Neutrino-2 gets 1,412: 85 lost, 60 gained, so 1.5 points behind (p = 0.046, we hadn't planned this count beforehand). on the 400 tool calls it is 343 against 360.

the benchmarks are fixed subsets, so don't compare them with published scores. both tables ran in Fermion's engine (0.3.24) on the original file with the removed parts switched off. the reading test ran in smolcore (a test version between 0.4.0 and 0.5.0).

## how to run

the file only works with our own engine, [smolcore](https://github.com/therodentcompany/smolcore). you need Linux, an NVIDIA card with about 6 GB of free memory (our estimate) and Python 3.11 or newer. we have tested it on an RTX 5070 and an RTX 3080.

```bash
python3 -m venv smol && source smol/bin/activate
pip install git+https://github.com/therodentcompany/smolcore

hf download therodentcompany/smoltrino --local-dir smoltrino
smolcore --model smoltrino/smoltrino.ncut3 --parallel 1
```

then open http://127.0.0.1:8000 or use any OpenAI client.

**new (december 29):** smolcore 0.5.0 reads prompts in about 36 % less time with smoltrino (2,019 tokens in 0.63 s, was 0.98 s) and writes 25 % faster at temperature .6. update with `pip install -U git+https://github.com/therodentcompany/smolcore`. the model file has not changed.

weights: [huggingface.co/therodentcompany/smoltrino](https://huggingface.co/therodentcompany/smoltrino).

## smoltrino-reader

[smoltrino-reader](https://huggingface.co/therodentcompany/smoltrino-reader) is a 2.60 GB cut of smoltrino for one job: answering questions from text you give it. it gets 67.95 % on the MuSiQue reading test, where Neutrino-2 gets 68.40 %. outside of reading it lost most of its skills (2 % on MATH, 0 % on HumanEval+), so use smoltrino for everything else.

## license

the weights are under the Fermion Community License 1.1, the same as Neutrino-2.

Powered by Neutrino, Fermion Research. smoltrino is independent work, not made or endorsed by Fermion Research.
