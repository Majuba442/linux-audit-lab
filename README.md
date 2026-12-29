# Linux Audit Lab: Brightwater Clinic

A guided practice lab from a Computer Fundamentals learning path. The clinic, server and data are fictional, and all commands ran in a simulated browser terminal.

## Scenario

As a junior IT helper, I gathered information on the server `bw-srv-01` and the clinic's devices ahead of an insurance audit.

## 1. Device inventory and portal log

```bash
cat notes.txt
cat inventory/devices.csv
grep -c embedded inventory/devices.csv
grep embedded inventory/devices.csv | grep office
grep REJECTED /var/log/portal/app.log
echo "bw-thermo-01 is on the office network, move to IoT VLAN. Rejected portal input from 203.0.113.77" >> ~/audit-notes.txt
```

**Findings**

- 5 of the 8 listed devices are embedded.
- The smart thermostat `bw-thermo-01` is on the office network. **Recommendation:** move it to the IoT VLAN.
- The patient portal rejected bad input from the outside IP `203.0.113.77`, a possible sign of probing.

## 2. CPU and server load

```bash
cat /proc/cpuinfo
cat ~/hw/lscpu.txt
uname -m
grep L3 ~/hw/lscpu.txt
ps aux
cat /etc/cron.d/clamav-daily
```

**Findings**

- CPU model: [add model name]
- 4 cores with Hyper-Threading, giving 8 logical CPUs
- Architecture: x86_64
- L3 cache: [add size]
- The busy process was `clamscan` (ClamAV antivirus), started by cron.
- Scan start time: [add time]. **Recommendation:** if this falls in working hours, move the scan to after hours rather than disabling it.

## What I learned

- Reading and filtering files with `cat`, `grep` and pipes
- Telling general-purpose and embedded devices apart, and why network segmentation matters
- How input validation shows up in application logs
- Checking CPU details and running processes
- High CPU use alone does not prove malware: check what the process is and what started it
