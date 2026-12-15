# Reproducing Occupant-aware Agentic IVI system Demo
## on HP Z2 miniworkstation system (w/o NPU)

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
