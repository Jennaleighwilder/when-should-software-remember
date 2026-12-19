# When Should Software Remember?

**Jennifer Leigh West · WrenTech · Working paper · December 19, 2026**

If I tell you I got all six of my kids in the car, you know where the kids ended up. You have absolutely no idea what it took to get them there.

I ran into the same problem with a software lab I built called WREN.

Five broken C++ programs. Three ways of tackling each one. All fifteen repairs passed the final checks.

Well, hell. Did remembering an earlier job help?

[Read the one-page brief](WREN-Brief.pdf) · [Read the paper](When-Should-Software-Remember.pdf) · [Download the numbers and analysis script](WREN-Analysis.zip)

## I counted how many fixes WREN had to test

| What I gave it | Candidate checks across five jobs |
|---|---:|
| An empty library | 54 |
| A repair rule from an unrelated kind of job | 54 |
| The right family of rules, chosen in advance | 23 |

I can tell you that saved 31 checks. I can also tell you the ten earlier jobs that taught WREN those rules took 106 checks.

Would I have done those jobs anyway? That’s the question that changes my answer.

I picked these five cases. In a longer run they accounted for just 33 of 451 checks across 17 jobs that reused a repair family. Page four shows you exactly where they fell.

## Check my arithmetic

Unzip the supplement and read README.txt. The included Python 3 script computes the comparisons from the three CSVs using the standard library. It doesn’t run the private repair engine. Counts measure public test runs on candidate edits. Time and money are separate questions.

I founded WrenTech and developed WREN. AI tools helped with development, testing, analysis and writing. This working paper has not been peer reviewed.

**For interviews or research questions** · wren@wrentech.net
