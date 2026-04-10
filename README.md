# LetsTrust TPM Module on a NanoPi M4

This repositories contain the instructions to get a LetsTrust module working on a NanoPi M4 SBC. I assume you are using a Armbian installation (tested to run on trixie).

## General steps

1. Enable the right kernel drivers
2. Enable the right device overlay

## 1. Recompile the kernel

Use the Armbian build tool to compile the kernel with TPM support.

### 1.1 Get the Armbian build tool
```sh
git clone https://github.com/armbian/build --depth=1
cd ./build
```

### 1.2 Configure the kernel

`./compile.sh BOARD=nanopim4 BRANCH=current KERNEL_GIT=shallow kernel-config`

Change this in the menuconfig

```
Device Drivers
  --> Character devices
    --> [*] Hardware random number generator core support           (CONFIG_HW_RANDOM_TPM)
    --> [*] TPM Hardware Support                                    (CONFIG_TCG_TPM)
      --> [*] TPM Interface Specification 1.3 / TPM 2.0 FIFO - SPI  (CONFIG_TCG_TIS_SPI)
```

Set both to `[*]` (built-in, press Y). Save and exit.

### 1.3 Build the kernel

```sh
./compile.sh BOARD=nanopim4 BRANCH=current KERNEL_GIT=shallow kernel
```

Output `.deb` will be in `~/build/output/debs/`.

### 1.4 Install new kernel and reboot

```sh
# On the build machine
scp ~/build/output/debs/linux-image-current-rockchip64_*.deb user@nanopi:~

# On the Nano Pi M4

sudo dpkg -i linux-image-current-rockchip64_*.deb
sudo reboot
```

### 1.4 Verify after reboot

```sh
uname -r

grep -i tcg_tis_spi /boot/config-$(uname -r)
# Should return 
# CONFIG_TCG_TIS_SPI=y
# CONFIG_TCG_TIS_SPI_CR50 is not set
```

## 2. Enable the device overlay

Gotchas: The Raspberry Pi has two chip-select pins (CS0, CS1). The NanoPi M4 only has one CS0 pin. This device overlay forces the SPI master to use GPIO pin 26 (GPIO4_C5) as the chip-select pin as the LetsTrust TPM module works with CS1 by default. Alternatively, you could move a 0-ohm resistor to enable CS0.

### 2.1 Copy the dts to the NanoPi M4. Build and let uboot load it at boot.

```sh
sudo armbian-add-overlay rockchip-rk3399-tpm-slb9670.dts
```

### 2.2 Reboot

### 2.3 Check

```sh
cat /proc/device-tree/spi@ff1d0000/status 2>/dev/null && echo
# Should return 'okay'

ls /dev/tpm* 2>/dev/null || echo "none"
# Should return
# /dev/tpm0  /dev/tpmrm0


sudo dmesg | grep -i "spi\|tpm" | grep -v "GICv3\|systemd"
# Should loosely return 
# [    1.978871] tpm_tis_spi spi1.0: 2.0 TPM (device-id 0x1D, rev-id 54)

sudo apt install tpm2-tools

sudo tpm2_getcap properties-fixed
# Should show TPM2_PT_MANUFACTURER
```
