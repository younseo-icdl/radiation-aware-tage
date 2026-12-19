# ReTAGE

Use Linux x86-64, Python 3.12, GCC/G++ 13, GNU Make, Git, zlib and the Python development headers. Set CC and CXX to the GCC 13 toolchain before building. The checksum workload depends on the compiler's code generation.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
make -j4 test
python tools/gem5.py prepare --x87-workload-compat
python tools/gem5.py build --jobs 8 --cxx "$(command -v g++)"
make gem5-test
```

Use fresh build and output paths for independent runs. The C++ replay measures predictor behavior. The X86 O3 configuration in `simulation/gem5/configs/native_study.py` measures program time. The history subsystem is in `tage/rtl`, with the Cadence flow under `simulation/eda`. The report appendix describes the experiment inputs and result tables.

The TAGE backend and simulator overlay derive from gem5. Their original notices remain in the source. The exact upstream revision is in `simulation/gem5/VERSION`. Supply licensed benchmarks, EDA tools and process libraries locally.
