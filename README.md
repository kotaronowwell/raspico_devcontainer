# raspico_devcontainer
A DevContainer development environment for Raspberry Pi Pico / Pico 2.

## Hello World over UART

The sample in `examples/hello_uart` prints `Hello, world!` once per second
over UART0. From the repository root in the Dev Container, build for your board.

```sh
# Pico (RP2040)
cmake -S . -B build -G Ninja -DPICO_BOARD=pico -DCMAKE_BUILD_TYPE=Debug
cmake --build build

# Pico 2 (RP2350, Arm)
cmake -S . -B build-pico2 -G Ninja -DPICO_BOARD=pico2 -DCMAKE_BUILD_TYPE=Debug
cmake --build build-pico2
```

Hold BOOTSEL while plugging the target board into the host computer, then copy
`hello_uart.uf2` from the selected build directory to the drive that appears.
For SWD flashing and debugging, use `hello_uart.elf` from the same directory
with the OpenOCD steps below. Resume execution after the debugger stops at `main`.

To see the output, connect the target board to the UART port of a Raspberry Pi
Debug Probe or to a USB-to-UART adapter with 3.3 V logic.

| Pico / Pico 2 | Probe or adapter |
| --- | --- |
| GP0 / UART0 TX (pin 1) | RX |
| GND (pin 3) | GND |

Connect the probe or adapter to the host computer over USB and open its serial
port (the COM port on Windows) at 115200 baud, 8 data bits, no parity, 1 stop
bit, and no flow control. See the [Debug Probe serial connection guide](https://www.raspberrypi.com/documentation/microcontrollers/debug-probe.html#serial-connections).

## Flashing and debugging with OpenOCD on Windows

Run OpenOCD on Windows and connect to it over TCP from GDB inside the DevContainer.
Windows handles USB access, so usbipd and USB passthrough to the container are not required.
These instructions cover the Arm cores of the RP2040 / RP2350. They do not cover RISC-V debugging on the RP2350.

### Preparing the debug probe

- Raspberry Pi Debug Probe: use the debugprobe firmware.
- Pico 2: flash `debugprobe_on_pico2.uf2` from the official debugprobe release using BOOTSEL mode.
  Connect GP2 on the probe to SWCLK on the target, GP3 to SWDIO, and GND to GND.

Both probes use CMSIS-DAP, so they share the same OpenOCD interface configuration.
Power the target board separately and connect the probe to Windows via USB.

### OpenOCD on Windows

Extract the Windows binaries of Raspberry Pi's OpenOCD fork into a dedicated folder.
Use a distribution that includes `scripts/target/rp2040.cfg` and `scripts/target/rp2350.cfg`.
Run the following PowerShell commands from the extracted folder, adjusting the paths to match the locations of the executable and scripts.

RP2040:

```powershell
.\bin\openocd.exe -s .\scripts -c "bindto 0.0.0.0" -c "tcl_port disabled" -c "telnet_port disabled" -f interface/cmsis-dap.cfg -f target/rp2040.cfg -c "adapter speed 5000"
```

RP2350 (Arm):

```powershell
.\bin\openocd.exe -s .\scripts -c "bindto 0.0.0.0" -c "tcl_port disabled" -c "telnet_port disabled" -f interface/cmsis-dap.cfg -f target/rp2350.cfg -c "adapter speed 5000"
```

Stop and restart OpenOCD when switching targets. If the connection is unstable, lower `adapter speed` to 1000.
In Windows Firewall, allow inbound connections to OpenOCD on TCP port 3333 only from the WSL/Docker network you use.
The GDB port has no authentication, so do not expose it to the internet.

### Connecting from the container

1. Rebuild the DevContainer.
2. Build the target CMake project with the Debug configuration. Use `PICO_BOARD=pico` for the original Pico
   or `PICO_BOARD=pico2` for Pico 2. When switching boards, clear the previous CMake cache or use a separate build directory.
3. Start OpenOCD on Windows with the configuration for your target.
4. In VS Code's Run and Debug view, select `Pico / Pico 2: Windows OpenOCD (Arm)`.
5. Enter the absolute path to the built ELF file and the OpenOCD connection address.
   Starting a debug session flashes the ELF, resets the target, and stops at `main`. Build the project beforehand.

With Docker Desktop, try `host.docker.internal:3333` first.
If the hostname cannot be resolved or Windows cannot be reached, such as when using Docker Engine inside WSL,
use a Windows IPv4 address reachable from the container, followed by `:3333`.
Inside the container, `localhost` does not refer to Windows. The IP address may change when using WSL with NAT networking.

This connection is for flashing and debugging over SWD. USB serial and picotool USB connections require separate configuration.

References:
- [Official debugprobe repository and releases](https://github.com/raspberrypi/debugprobe)
- [Raspberry Pi's OpenOCD fork](https://github.com/raspberrypi/openocd)
- [Cortex-Debug configuration reference](https://github.com/Marus/cortex-debug/blob/master/debug_attributes.md)

## Spell checking

The Dev Container installs both Git hooks on creation. Outside the container,
install `pre-commit` and `codespell`, then run `pre-commit install` in the repository.

Codespell checks staged text files and the commit message for common English
misspellings. If a check fails, correct the spelling, stage any file changes,
and retry the commit. Run `pre-commit run --all-files` to check all tracked files.
