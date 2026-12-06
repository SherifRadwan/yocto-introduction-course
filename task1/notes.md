# Build Notes

## Toolchain Used
- **Cross-Compiler:** Arm GNU Toolchain for AArch64 Linux (`aarch64-linux-gnu-`, `nm`, `readelf`) for install the tool chain `sudo apt install gcc-aarch64-linux-gnu`

- **option** you can download the tool chain and add the path to the env and run through it 
```bash
export PATH="$(pwd)/<toolchain-dir>/bin:$PATH"
export CROSS_COMPILE="aarch64-linux-gnu-"
```


- **Selection Mechanism:** Controlled via `CROSS_COMPILE` in the `Makefile` so host `gcc` is not hardcoded into rules.

## Build Command
Clean prior artifacts and build both the shared library (`build/libmessage.so`) and executable (`build/app`) for AArch64:

```bash
make clean
make CROSS_COMPILE=aarch64-linux-gnu-