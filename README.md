# Mini Firewall 🔥

A lightweight, cross-platform command-line firewall utility written in modern C++ for blocking IP addresses and ports with system-level firewall integration.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: C++](https://img.shields.io/badge/Language-C%2B%2B-blue.svg)](https://isocpp.org/)
[![Platform: Windows | Linux | macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-green.svg)](#platform-support)
[![Status: Active](https://img.shields.io/badge/Status-Active-brightgreen.svg)](#)

## Overview

Mini Firewall is a system-level firewall tool that allows you to programmatically block/unblock network traffic by IP address or port using native OS firewall APIs. Perfect for network security testing, automation, and system administration tasks.

## Features

✅ **Block Specific IP Addresses** — Prevent all traffic from/to a single IP  
✅ **Block Specific Ports** — Block inbound/outbound traffic on any port  
✅ **Reset All Rules** — Quickly restore full network access  
✅ **Cross-Platform** — Works on Windows, Linux, and macOS  
✅ **Interactive CLI** — User-friendly command-line menu interface  
✅ **System Integration** — Uses native firewall APIs (Windows Defender Firewall, iptables, pf)  
✅ **Lightweight** — Minimal dependencies, fast execution  

## Requirements

- **C++ Compiler**: GCC 7.0+, Clang 5.0+, or MSVC 2019+
- **OS Privileges**: Administrator/root access required for firewall operations
- **Platform**:
  - Windows 7+ (uses Windows Defender Firewall)
  - Linux 2.4+ (uses netfilter/iptables)
  - macOS 10.10+ (uses pfctl)

## Installation

### Linux / macOS

```bash
# Clone the repository
git clone https://github.com/MuhammadSaeedAnwar/cpp-mini-firewall.git
cd cpp-mini-firewall

# Compile
g++ -std=c++17 -O2 firewall.cpp -o firewall

# Run with sudo (root access required)
sudo ./firewall
```

### Windows

```cmd
REM Clone the repository
git clone https://github.com/MuhammadSaeedAnwar/cpp-mini-firewall.git
cd cpp-mini-firewall

REM Compile with MinGW or MSVC
g++ -std=c++17 -O2 firewall.cpp -o firewall.exe

REM Run as Administrator
firewall.exe
```

## Usage

Start the interactive menu:

```bash
sudo ./firewall    # Linux/macOS
firewall.exe       # Windows (as Admin)
```

## License

MIT License — See [LICENSE](LICENSE) file for details.

## Author

**Muhammad Saeed Anwar**  
- GitHub: [@MuhammadSaeedAnwar](https://github.com/MuhammadSaeedAnwar)
- Email: malik.saed555@gmail.com

---

**Status**: Production-Ready  
**Version**: 1.0.0  
**Last Updated**: August 2026
