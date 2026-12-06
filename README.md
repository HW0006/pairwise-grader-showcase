# pairwise-grader: an AI judge that checks itself

**English** | [繁體中文](README.zh-TW.md)

Give it a question and two answers, A and B. An AI judge (Claude Opus 5.5) says which answer is better. AI judges often favor whichever answer they read first, so each pair is judged twice: once A-then-B, once B-then-A. If both rounds pick the same answer, it wins. If they disagree, the pair is a tie and is marked inconsistent.

![Hand-drawn diagram: a question with answers A and B is judged twice, the second time with the order swapped. If both rounds pick the same answer it wins; if not, it is a tie.](images/how-it-works.png)

This page is a summary. The code is in a private repository. **I'm happy to walk through it live.**

## Results

- On 4 sample pairs (facts, science, code and tone), the judge picked the right answer 4 out of 4 times, and both orderings agreed 4 out of 4 times.
- 5 offline tests check the swap logic, including that a judge who always picks the first answer gets a tie, not a win.

## Limits

- The live test is small: 4 pairs.
- Judging twice doubles the cost.
- I have not measured how often it agrees with human graders.
- A tie can mean the answers are equally good or that the judge was biased; the "inconsistent" mark tells them apart.

**Built with:** Python and the Claude API.
