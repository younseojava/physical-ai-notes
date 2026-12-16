# Reproducing Occupant-aware Agentic IVI system Demo
## on HP Z2 miniworkstation system (w/ NPU)

### Checking HP Z2 Mini G1a
`lscpu | grep "Model name"; free -g | sed -n 2p; uname -r`
```
Model name:                              AMD RYZEN AI MAX+ PRO 395 w/ Radeon 8060S

               total        used        free      shared  buff/cache   available
Mem:              94           9          72           0          15          84
Swap:              7           0           7

7.0.0-44-generic
```
`lspci -nn | grep -iE "l7f0|neural|signal processing|display|vga"`
```
c4:00.0 Display controller [0380]: Advanced Micro Devices, Inc. [AMD/ATI] Device [1002:1586] (rev d1)
c5:00.1 Signal processing controller [1180]: Advanced Micro Devices, Inc. [AMD] Device [1022:17f0] (rev 11)
```
`ls -l /dev/accel/ 2>&1; lsmod | grep -i amdxdna`
```
total 0
crw-rw---- 1 root render 261, 0 Dec 14 12:25 accel0
amdxdna               180224  0
amd_pmf               126976  1 amdxdna
gpu_sched              69632  2 amdxdna,amdgpu
```
`vulkaninfo --summary | grep -iE "deviceName|driverName"`
```
        deviceName         = Radeon 8060S Graphics (RADV GFX1151)
        driverName         = radv
        deviceName         = llvmpipe (LLVM 20.1.2, 256 bits)
        driverName         = llvmpipe
```
`for f in /sys/class/drm/card*/device/mem_info_{vram,gtt}_total; do echo "$f $(( $(cat $f)/2**30 )) GiB"; done 2>/dev/null`
```
/sys/class/drm/card1/device/mem_info_vram_total 32 GiB
/sys/class/drm/card1/device/mem_info_gtt_total 47 GiB
```
- These checks confirm the system do have XDNA 2 NPU - "Signal processing controller"
- NPU driver `amdxdna` is up and the device node exists
- iGPU: 8060S, driver radv
- Memory: 94GB total, 82 GB available, well above demo requirement

### Reproduction according to `docs/REPRODUCE.md`
- [x] Prepare the machine
  - [x] System packages
  - [x] GPU access
  - [x] NPU:  install Ryzen AI Software for Linux
- [x] Get the code
- [x] Build the Python environments
    `./tools/setup_envs.sh all`
    ```
    == cockpit: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv
      ok (63 packages)
    == torch: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv-torch (from https://nightly.repo.amd.com/rocm/pytorch/whl-next/ and     https://nightly.repo.amd.com/rocm/core/whl-next/)
      torch 2.16.0a0+rocm10.3.0a20261129 hip 7.18.26473
      gpu True
      GPU kernel ok, sum 262144.0
    == voice: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv-voice
      torch 2.16.0a0+rocm10.3.0a20261129 hip 7.18.26473
      ok (90 packages)
    == music: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv-music
      torch 2.16.0a0+rocm10.3.0a20261129 hip 7.18.26473
      ACE-Step source linked from models/weights/ace-step
      ok (108 packages)
    == video: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv-video
      torch 2.16.0a0+rocm10.3.0a20261129 hip 7.18.26473
      ok (48 packages)
    ```
- [x] Check python environments
  ```
  .venv/bin/python -c "import PySide6; print(PySide6.__version__)" 
  6.12.0

  .venv-torch/bin/rocm-sdk version 
  10.3.0a20261129

  .venv-torch/bin/python -c "import torch; print(torch.__version__, torch.version.hip, torch.cuda.is_available())"
  2.16.0a0+rocm10.3.0a20261129 7.18.26473 True

  .venv-voice/bin/python -c "import torch; print(torch.cuda.is_available())"
  True

  ./tools/setup_envs.sh torch
  == torch: /home/younsroh/Documents/codes/occupant-aware-agentic-ivi/.venv-torch (from https://nightly.repo.amd.com/rocm/pytorch/whl-next/ and   https://nightly.repo.amd.com/rocm/core/whl-next/)
    torch 2.16.0a0+rocm10.3.0a20261129 hip 7.18.26473
    gpu True
    GPU kernel ok, sum 262144.0
  ```
- [x] Build the engines
  ```
  ./tools/build_engines.sh llama
  ./tools/build_engines.sh sd
  ./tools/build_engines.sh liquid
  ./tools/build_engines.sh flm
  ```
  - These all finish without error: `=== done. Binaries are in /home/younsroh/ai-tools (the start scripts find them there)`
  - Check:
  ```
  "$AI_TOOLS/llama.cpp/build/bin/llama-cli" --list-devices
  Available devices:
    Vulkan0: Radeon 8060S Graphics (RADV GFX1151) (80927 MiB, 74803 MiB free)
  
  "$AI_TOOLS/stable-diffusion.cpp/build/bin/sd-cli" --help | head -1
  stable-diffusion.cpp version master-1106-532d2c1, commit 532d2c1

  "$AI_TOOLS/fastflowlm/flm" validate
  [Linux]  Kernel: 7.0.0-44-generic
  [ERROR]  NPU firmware version on /dev/accel/accel0 is incompatible. Please update NPU firmware!
  [Linux]  NPU: /dev/accel/accel0 with 8 columns
  [Linux]  NPU FW Version: 1.0.0.166
  [Linux]  amdxdna version: 0.7
  [Linux]  Memlock Limit: 12039 MB
  [Linux]  NPU platform: aie2p
  ```
  - FIX: Install latest NPU driver. Instruction: https://ryzenai.docs/amd.com/en/latest/linux.html
    - Download the NPU driver package from [Ryzen AI Linux Drivers](https://download.amd.com/opendownload/RyzenAI/1.9.0/RAI_1.9_Linux_NPU_XRT.zip?_gl=1*t3cyhp*_gcl_au*MTUyNTI4NzUzMi4xNzk3MDMxNDgxLjk0Mzg3OTYwMi4xNzk3MzEzMjcyLjE3OTczMTM2NDk.*_ga*MTE0NDgwODYwMy4xNzk3MDMxNDgy*_ga_5KTY6V8M8J*czE3OTczMTMyMjAkbzgkZzEkdDE3OTczMTM2NDkkajU5JGwwJGgw)
    - The downloaded file is:  `RAI_1.9_Linux_NPU_SRT.zip`
    - Extracted files:
    ```
    xrt_202620.2.26.89_24.04-amd64-base.deb
    xrt_202620.2.26.89_24.04-amd64-base-dev.deb
    xrt_202620.2.26.89_24.04-amd64-npu.deb
    xrt_plugin.2.26.260102.59.release_24.04-amd64-amdxdna.deb
    ```
    - Install with `sudo apt install --fix-broken -y ./xrt_202620.2.26.89_24.04-amd64-base.deb`, etc.
    - Verify:
    ```
    source /opt/xilinx/xrt/setup.sh
    Autocomplete enabled for the xrt-smi command
    XILINX_XRT        : /opt/xilinx/xrt
    PATH              : /opt/xilinx/xrt/bin:/home/younsroh/.local/bin:/home/younsroh/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/    sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/snap/bin:/home/younsroh/.lmstudio/bin
    LD_LIBRARY_PATH   : /opt/xilinx/xrt/lib
    PYTHONPATH        : /opt/xilinx/xrt/python

    xrt-smi examine
    System Configuration
      OS Name              : Linux
      Release              : 7.0.0-44-generic
      Machine              : x86_64
      CPU Cores            : 32
      Memory               : 96319 MB
      Distribution         : Ubuntu 24.04.5 LTS
      GLIBC                : 2.39
      Model                : HP Z2 Mini G1a Workstation Desktop PC
      BIOS Vendor          : HP
      BIOS Version         : X53 Ver. 01.05.02
      Processor            : AMD RYZEN AI MAX+ PRO 395 w/ Radeon 8060S
    
    XRT
      Version              : 2.26.89
      Branch               : HEAD
      Hash                 : e9db9ab15f10173f8d2fc93ff92ab4c7eb09d2e6
      Hash Date            : Thu, 13 Aug 2026 13:49:05 -0700
      amdxdna Version      : 7.0.0-44-generic
      virtio-pci Version   : 7.0.0-44-generic
      NPU Firmware Version : 1.0.0.166
    
    Device(s) Present
    |BDF             |Name          |Architecture  |Topology  |
    |----------------|--------------|--------------|----------|
    |[0000:c5:00.1]  |RyzenAI-npu5  |aie2p         |6x8       |   <==== NPU device found!
    ```
  - FIX 2: Install Ryzen AI software
  - Installer downloaded under $HOME/Downloads, software installed under $HOME/ryzen_ai
  - Installation test fails with error:
    ```
    cd $HOME/ryzen_ai/venv/quicktest
    python quicktest.py
    ...
    2026-12-14 22:17:18.366405021 [F:onnxruntime:, runner_requests_queue.cpp:178 runner_requests_queue.cpp] -- Error: Failed to create runner: No such library '/home/younsroh/ryzen_ai/venv/lib/python3.12/site-packages/voe/lib/libxrt_core.so.2'
    ```
  - FIX:
    ```
    mkdir -p ~/ryzenai
    ln -s ~/ryzen_ai/venv ~/ryzenai/venv
    cp tools/npu/ryzenai-env.sh ~/ryzenai/env.sh
    bash -c 'source ~/ryzenai/env.sh && cd ~/ryzen_ai/venv/quicktest && python quicktest.py'
    ```    
  - Another error:
    ```
    2026-12-14 22:46:04.661660225 [F:onnxruntime:, DpuKernelRunner.cpp:2183 DpuKernelRunner.cpp] DPU timeout: (Exception type: St13runtime_error), Timeout layer name:[subgraph___conv1_Conv_output_0_vaip_3_], qds_device::wait() unexpected command state
    ```
  - Cause: the new NPU driver from `xrt_plugin-amdxdna` was never built, so the in-tree driver (0.7) and the old firmware (1.0.0.166) were still running
    ```
    modinfo amdxdna | grep filename
    filename:       /lib/modules/7.0.0-44-generic/kernel/drivers/accel/amdxdna/amdxdna.ko.zst    <==== in-tree driver, not DKMS

    ls /usr/src | grep -i xdna
    xrt-amdxdna-2.26.260102.59.release    <==== driver source is installed, but not built

    ls /var/lib/dkms
    ls: cannot access '/var/lib/dkms': No such file or directory    <==== dkms is not installed

    ls /lib/firmware/amdnpu/17f0_11/
    1.7_npu.sbin.1.1.2.65  npu.dev.sbin  npu.sbin.1.0.0.166.zst  npu.sbin.zst
    ```
    - The new firmware (1.1.2.65, `npu.dev.sbin`) is installed, but only the DKMS driver loads it
  - FIX 3: Install `dkms` and build the driver
    ```
    sudo apt install -y dkms
    sudo dkms install xrt-amdxdna/2.26.260102.59.release -k $(uname -r)
    sudo reboot
    ```
  - After reboot, the DKMS driver is installed, but the NPU disappears:
    ```
    modinfo amdxdna | grep filename
    filename:       /lib/modules/7.0.0-44-generic/updates/dkms/amdxdna.ko.zst

    "$AI_TOOLS/fastflowlm/flm" validate
    [Linux]  Kernel: 7.0.0-44-generic
    [ERROR]  No NPU device found.
    [Linux]  Memlock Limit: 12039 MB
    [Linux]  NPU platform: aie2p
    ```
  - Cause: Secure Boot is on, and DKMS signed the driver with a local key (MOK) that is not enrolled, so the kernel refuses to load it. The in-tree driver is replaced, so no NPU driver is running and `/dev/accel/accel0` is gone
    ```
    mokutil --sb-state
    SecureBoot enabled

    modinfo amdxdna | grep signer
    signer:         mt-baekdu-lx Secure Boot Module Signature key

    mokutil --test-key /var/lib/shim-signed/mok/MOK.der
    /var/lib/shim-signed/mok/MOK.der is not enrolled
    ```
  - FIX 4: Enroll the DKMS signing key (needs the local monitor and keyboard; does not work over SSH)
    ```
    sudo mokutil --import /var/lib/shim-signed/mok/MOK.der    # set a one-time password
    sudo reboot
    ```
    - At the blue "MOK management" screen (only ~10 seconds): Enroll MOK → Continue → Yes → enter the password → Reboot
    - Keeps Secure Boot on; later DKMS rebuilds (e.g. after a kernel update) are signed with the same key and load automatically
  - Verify:
    ```
    mokutil --test-key /var/lib/shim-signed/mok/MOK.der
    /var/lib/shim-signed/mok/MOK.der is already enrolled

    ls -l /dev/accel
    crw-rw-rw- 1 root render 261, 0 Dec 15 14:33 accel0

    "$AI_TOOLS/fastflowlm/flm" validate
    [Linux]  Kernel: 7.0.0-44-generic
    [Linux]  NPU: /dev/accel/accel0 with 8 columns
    [Linux]  NPU FW Version: 1.1.2.65
    [Linux]  amdxdna version: 0.16
    [Linux]  Memlock Limit: 12039 MB
    [Linux]  NPU platform: aie2p

    xrt-smi examine
      ...
      amdxdna Version      : 2.26.260102.59.release_20261022, 6b78ab22364c74e9bc51c667ba11ad087cde4be2
      NPU Firmware Version : 1.1.2.65    <==== new firmware loaded

    bash -c 'source ~/ryzenai/env.sh && cd ~/ryzen_ai/venv/quicktest && python quicktest.py'
    ...    <==== completes successfully, no DPU timeout
    ```