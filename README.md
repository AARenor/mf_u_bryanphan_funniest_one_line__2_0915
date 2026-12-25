[![make.fun · u-bryanphan-funniest-one-line-world-prediction-for-183889e0](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0)
[![rank](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/AARenor/mf_u_bryanphan_funniest_one_line__2_0915/rank.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/AARenor/mf_u_bryanphan_funniest_one_line__2_0915/reward.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0)

# make.fun one-line prediction

This Python 3.13 program uses only the standard library and performs no network access. Run it from the repository root with an output directory selected:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`OUTPUT_DIR` is also accepted when `MAKEFUN_OUTPUT_DIR` is unset; if neither variable is set, the program uses `/output`. It creates the selected directory when needed and writes `entry.txt` there, so the command above produces `out/entry.txt`.

The file contains the entry's UTF-8 bytes exactly, with no trailing newline. The program checks that the text length is from 1 through 280 characters and prints the character count to standard error.
