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