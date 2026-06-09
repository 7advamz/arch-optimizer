# Arch Linux System Optimizer

A comprehensive bash script that upgrades your Arch Linux system, installs mandatory packages, and optimizes it based on your hardware configuration.

## Features

- **System Upgrade**: Performs a full system upgrade using `pacman -Syu`
- **Mandatory Package Installation**: Automatically detects and installs essential packages
- **Yay AUR Helper**: Installs yay for easy AUR package management
- **Hardware Detection**: Identifies CPU, GPU, RAM, and storage type
- **GPU Driver Installation**: Installs appropriate drivers for NVIDIA, AMD, or Intel GPUs
- **Hardware-Based Optimization**:
  - SSD optimization (fstrim, swappiness)
  - High RAM optimization (cache pressure)
  - CPU-specific optimizations (microcode, performance governor)
- **Performance Monitoring Tools**: Installs tools like iotop, nethogs, glances, bpytop
- **System Cleanup**: Removes orphan packages, cleans package cache, and journal logs
- **Detailed Report**: Generates a comprehensive optimization report

## Requirements

- Arch Linux or Arch-based distribution
- Root/sudo access
- Internet connection

## Usage

```bash
sudo ./arch-optimizer.sh
```

**Important:** The script should be run with sudo from a regular user account. This allows the script to:
- Use sudo for specific privileged operations only
- Run makepkg as a regular user (required for AUR packages)
- Follow Arch Linux security best practices

## What It Does

### 1. System Upgrade
- Updates package databases
- Upgrades all installed packages

### 2. Mandatory Packages
Installs essential packages including:
- base-devel, git, vim, nano
- wget, curl, htop, tmux
- unzip, zip, tree, rsync
- openssh, ufw, fail2ban
- python, python-pip, flatpak, snapd

### 3. Yay AUR Helper
- Clones yay from AUR
- Builds and installs yay for AUR package management

### 4. Hardware Detection
Detects and reports:
- CPU vendor, model, and core count
- GPU type (NVIDIA/AMD/Intel)
- Total RAM
- Storage type (SSD/HDD)
- Virtualization environment

### 5. GPU Drivers
Automatically installs appropriate drivers based on kernel:
- **NVIDIA**: Detects kernel and installs nvidia, nvidia-lts, or nvidia-dkms accordingly
- **AMD**: xf86-video-amdgpu, mesa, vulkan-radeon
- **Intel**: xf86-video-intel, mesa, vulkan-intel

### 6. System Optimization
- Enables parallel downloads in pacman
- SSD optimizations (fstrim timer, reduced swappiness)
- High RAM optimizations (vfs cache pressure)
- CPU microcode installation (Intel/AMD)
- CPU performance governor (desktop systems)

### 7. Monitoring Tools
Installs performance monitoring tools:
- iotop, nethogs, sysstat
- ncdu, glances, bpytop

### 8. System Cleanup
- Removes orphan packages
- Cleans package cache (keeps last 3 versions)
- Cleans journal logs (keeps last 7 days)

### 9. Report Generation
Creates a detailed report at `/var/log/arch-optimizer-report.txt` containing:
- Hardware information
- System information
- Package statistics
- Disk and memory usage
- Applied optimizations

## Safety Notes

- The script uses sudo for specific privileged operations only
- makepkg is never run as root (security requirement)
- Always review the script before running
- A system reboot is recommended after optimization
- The script uses `--noconfirm` for pacman operations

## Customization

You can modify the script to:
- Add/remove packages from the mandatory list
- Adjust optimization parameters
- Add custom hardware-specific optimizations
- Change cleanup retention policies

## Troubleshooting

If you encounter issues:
1. Ensure you have a stable internet connection
2. Check that your pacman mirrors are up to date
3. Review the generated report for details
4. Check system logs: `journalctl -xe`

## License

This script is provided as-is for educational and personal use.
