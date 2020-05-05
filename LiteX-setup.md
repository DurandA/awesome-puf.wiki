# Quick start guide (for advanced users)
1. Install Python 3.5+ and ~FPGA vendor's~ SymbiFlow development tools ([Project Trellis](https://github.com/SymbiFlow/prjtrellis#getting-started)/[Project IceStorm](http://www.clifford.at/icestorm/#install), [NextPNR](https://github.com/YosysHQ/nextpnr#nextpnr-ecp5) and [Yosys](https://github.com/YosysHQ/yosys#setup)).
2. Install Migen/LiteX and the LiteX's cores:
```sh
$ pip install git+https://github.com/m-labs/migen.git
$ pip install git+https://github.com/litex-hub/pythondata-software-compiler_rt.git
$ pip install git+https://github.com/enjoy-digital/litex.git
$ pip install git+https://github.com/litex-hub/litex-boards.git
$ pip install git+https://github.com/enjoy-digital/litedram.git
```
3. Install a RISC-V toolchain:
```sh
$ wget https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.1.0-2019.01.0-x86_64-linux-ubuntu14.tar.gz
$ tar -xvf riscv64-unknown-elf-gcc-8.1.0-2019.01.0-x86_64-linux-ubuntu14.tar.gz
$ export PATH=$PATH:$PWD/riscv64-unknown-elf-gcc-8.1.0-2019.01.0-x86_64-linux-ubuntu14/bin/
```
4. Build the target of your board...:
```sh
$ python -m litex_boards.community.targets.ecp5_evn --cpu-type vexriscv --cpu-variant=lite --x5-clk-freq 50000000 --gateware-toolchain=trellis
$ cd soc_basesoc_ecp5_evn/gateware && sh build_top.sh
```
5. Program the gateware to the FPGA:
```sh
$ openocd -f ecp5-evn.cfg -c "transport select jtag; init; svf soc_basesoc_ecp5_evn/gateware/top.svf; exit"
```

6. Run a terminal program on the board's serial port at 115200 8-N-1.
```sh
$ picocom -b 115200 /dev/ttyUSB1
```
  You should get the BIOS prompt.