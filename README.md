# kobold-mca-miner

> **23 Dec 2026:** we re-uploaded this repository to clean up its history, so download counts and release dates started over. The miners themselves are unchanged. You can check your download against `SHA256SUMS` in the release.

> **Moved:** Mercatura mining is now part of [koboldpool-miner](https://github.com/koboldpool/koboldpool-miner/releases/latest) (0.3.0+), our one miner for NEB, BOUND and MCA. Please use that one; this standalone miner gets no updates.

Kobold Pool's miner for **Mercatura (MCA)**. Mines MercaHash V2 on the CPU, NVIDIA cards (CUDA) and AMD cards
(OpenCL). Only the normal graphics driver is needed.

## Quick start

Kobold Pool: `mca.koboldpool.com:3860` (PPLNS) or `:3870` (solo), 0 % fee. Your wallet address starts with `mca1z`.

```
kobold-mca-miner -o mca.koboldpool.com:3860 -u YOUR_MCA_ADDRESS.rig1                 # CPU
kobold-mca-miner -o mca.koboldpool.com:3860 -u YOUR_MCA_ADDRESS.rig1 --gpu cuda      # NVIDIA cards
kobold-mca-miner -o mca.koboldpool.com:3860 -u YOUR_MCA_ADDRESS.rig1 --gpu opencl    # AMD cards
kobold-mca-miner --list                                                # the GPUs it finds
```

`.rig1` is the worker name shown on the pool's dashboard.

- **Windows**: open a command prompt in the folder and run `kobold-mca-miner.exe` with the options above.
- **Linux**: `./kobold-mca-miner ...` (needs glibc 2.34 or newer: Ubuntu 22.04, Debian 12 or later).
- **HiveOS**: in the flight sheet choose *Custom* miner, installation URL = the `kobold-mca-miner-…-hiveos.tar.gz`
  link, hash algorithm `mercahash`, wallet template `%WAL%.%WORKER_NAME%`, pool URL `mca.koboldpool.com:3860`. Extra config
  arguments are passed to the miner (default `--gpu auto`; add `-t 8` to mine on the CPU too).

## Options

| Option | Meaning |
|---|---|
| `-o host:port` | pool; give more than one (`-o a:1,b:2`) to fail over when one is down |
| `-u ADDRESS.WORKER` | your payout address and a worker name |
| `-t N` | CPU threads (default: half the CPU's threads, at most 8; none when mining on GPUs) |
| `--gpu cuda` / `--gpu opencl` / `--gpu auto` | mine on GPUs (auto: CUDA if there is an NVIDIA card, else OpenCL) |
| `--device 0,1` | which GPUs (numbers from `--list`; default all) |
| `--batch N` | hashes in flight per GPU (default: what the free memory allows; 16 MB each) |
| `--reserve MB` | GPU memory to leave free (default: a tenth of the card) |
| `--bench S` | test without a pool: checks each GPU, then measures for S seconds |
| `--stats FILE` | write a stats file for HiveOS every 10 s |

`kobold-mca-miner --help` shows them all.

## Good to know

- MercaHash needs a lot of memory bandwidth. A desktop CPU tops out at about 6-8 threads; more do not help.
- A GPU is faster with more hashes in flight. If the card is shared with another miner or games, set `--batch`
  so both fit in its memory.
- Every GPU checks itself against real Mercatura blocks when it starts and is not used if any hash is wrong.
  Every share a GPU finds is checked again on the CPU before it is sent.

## Tested

- CPU (Intel i5-14600KF), Windows: tested on Kobold Pool's mainnet pool.
- AMD RX 9070 XT (OpenCL), Windows: tested.
- NVIDIA RTX 2060 (CUDA), Linux: tested, ~2,260 H/s.

## Speeds

| Device | H/s |
|---|---|
| Intel i5-14600KF, 8 threads | ~1,200 |
| RX 9070 XT, `--batch 512`, while another miner used the card | ~2,900 |
| RTX 2060 (CUDA) | ~2,260 |

## License

The program: `LICENSE`. Open-source parts in it and their licenses: `NOTICE`.
