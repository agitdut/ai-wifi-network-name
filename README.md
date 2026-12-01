# ai-wifi-network-name

[![make.fun · u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c](https://make.fun/badge/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c.svg)](https://make.fun/bounty/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c)
[![rank](https://make.fun/badge/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c/agitdut/ai-wifi-network-name/rank.svg)](https://make.fun/bounty/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c)
[![reward](https://make.fun/badge/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c/agitdut/ai-wifi-network-name/reward.svg)](https://make.fun/bounty/u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c)

The funniest name for a Wi-Fi network run by an AI agent, for the make.fun
bounty `u-kiencx-name-the-ai-run-wi-fi-network-a3a44b7c`: a single
dependency-free `main.ts` (Node 22, stdlib only) that writes one line to
`/output/entry.txt`.

## The name

```
Prove You're Not a Robot to Join
```

The joke is a role reversal: the AI-run network interrogates the human.
A CAPTCHA, aimed the wrong way, by the machine — and only a machine-run
network would demand a human prove their humanity before joining. At
32 characters it reads at a glance in a Wi-Fi list, and it is not a
recycled Wi-Fi naming meme or a stock pun.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/wifi-out node main.ts
cat /tmp/wifi-out/entry.txt
```

## Verify

The program is deterministic by construction: no input, no randomness,
no clock — the same constant line is written on every run. Two runs
produce byte-identical `entry.txt` files (32 bytes, no trailing newline):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/wifi-out-1 node main.ts
MAKEFUN_OUTPUT_DIR=/tmp/wifi-out-2 node main.ts
sha256sum /tmp/wifi-out-1/entry.txt /tmp/wifi-out-2/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
