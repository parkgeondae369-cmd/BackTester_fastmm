Source : https://ziy.bio/FastMM/how-to/strategies/register-a-strategy/#out-of-tree-your-own-project.
<br>Thank you for making this project open source :)

**studying**
**1. Build against an installed FastMM**
```cpp
cmake --preset release -B build/sdk -DFASTMM_BUILD_TESTS=OFF -DFASTMM_BUILD_BENCH=OFF \
-DFASTMM_BUILD_EXAMPLES=OFF
cmake --build build/sdk && cmake --install build/sdk --prefix build/install
```
<br>
<img width="600"  alt="image" src="https://github.com/user-attachments/assets/c50d42c8-86ad-46f4-86f7-4aabff16de95" /><br><br><br><br>

**2.Run it**<br>
```cpp
./build/mm/mm-backtest --list-strategies --format json   //which strategy?
```

```cpp
./build/mm/mm-backtest --config configs/backtest-example.toml --data synthetic \
--strategy microprice_mm --param edge_ticks=1
```

```cpp
./build/release/bin/fastmm-sim-exchange --config configs/sim.toml &
FASTMM_SIM_API_KEY=sim-key FASTMM_SIM_API_SECRET=sim-secret ./build/mm/mm-live \
--config configs/sim-local.toml --strategy microprice_mm --duration 60s \
--journal runs/mm.fmj
./build/mm/mm-replay --journal runs/mm.fmj --verify
```
