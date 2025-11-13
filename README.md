# Port Scanner Evader/Detector

Network Security project exploring port scanning techniques and detection mechanisms. Created for the Network Security course at Tufts University.

## Components

**PortScan.py** - Basic TCP port scanner that scans all 65,536 ports on a target machine and records open ports to `scanner.txt`.

**PortScanToo.py** - Evasive port scanner that attempts to avoid detection by skipping every 15th port during scanning. Results saved to `scannertoo.txt`.

**PSDetect.py** - Port scanner detector that monitors network traffic using Scapy. Detects scanners by identifying 15 consecutive port scans within a 5-minute window. Alerts logged to `detector.txt`.

## Usage

```bash
# Basic scan
python3 PortScan.py <target_ip>

# Evasive scan
python3 PortScanToo.py <target_ip>

# Start detector (requires root/sudo)
sudo python3 PSDetect.py
```

## Requirements

- Python 3
- Scapy (for PSDetect.py)

## Author

Andrej Djokic (adjoki01)
April 2024
