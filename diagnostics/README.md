# Network Diagnostics

This directory contains sanitized diagnostic outputs collected during the UTM Ubuntu VM networking investigation.

## Diagnostic Categories

- Linux network interface configuration
- IPv4 routing tables
- NetworkManager configuration
- DNS resolution
- macOS VPN routing
- TCP and TLS connectivity
- HTTP response validation
- IPv6 connectivity testing

## Evidence Files

- before-recovery.txt — Initial networking failure
- after-recovery.txt — Successful IPv4 recovery
- ipv6-tests.txt — IPv6 connectivity investigation

## Limitations

The working IPv4 configuration was successfully validated. However, the definitive initiating root cause and complete VPN leak protection were not established.

Only actual observed diagnostic outputs should be included as evidence.
