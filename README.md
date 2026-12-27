# New Year out-of-office entry

[![make.fun · u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e)
[![rank](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/AARenor/mf_u_toan_dinh_the_funniest_out_o_3_1607/rank.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/leaderboard)
[![reward](https://make.fun/badge/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e/AARenor/mf_u_toan_dinh_the_funniest_out_o_3_1607/reward.svg)](https://make.fun/bounty/u-toan-dinh-the-funniest-out-of-office-reply-for-new-47b1089e)

## Run

Use Python 3.13 with the standard library only:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination folder when needed and writes `out/entry.txt`. When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` can select the folder instead; if neither variable is set, the folder is `/output`.

The entry is stored as UTF-8 bytes with no trailing newline. The program checks that its length is between 1 and 280 characters and prints the character count to stderr.
