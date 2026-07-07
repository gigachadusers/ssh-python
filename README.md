# 🔬 Technical Overview

## What is SSH Finder?

SSH Finder is a concurrent SSH authentication auditing utility written in Python. It is designed to validate SSH credentials across one or more hosts in environments where the operator has authorization to perform security assessments, credential validation, or infrastructure management.

Unlike simple sequential scripts, SSH Finder minimizes unnecessary network operations by filtering unreachable hosts before initiating SSH authentication attempts, significantly reducing execution time across large infrastructures.

---

# 🏛 Architecture

```
                 Input Sources
         ┌────────────────────────┐
         │ Hosts / Users / Passwords │
         └────────────┬───────────┘
                      │
                      ▼
          Host & Network Expansion
        (Single IP / CIDR / Host File)
                      │
                      ▼
          Reachability Verification
              ICMP Ping Filtering
                      │
                      ▼
          TCP SSH Port Validation
          (Default: Port 22)
                      │
                      ▼
      Cartesian Credential Generation
      Host × Username × Password
                      │
                      ▼
      Concurrent SSH Authentication
       ThreadPoolExecutor Workers
                      │
                      ▼
      Paramiko Authentication Engine
                      │
                      ▼
       Result Collection & Reporting
```

---

# Authentication Pipeline

Every authentication follows the same processing pipeline:

```
Read Configuration
        │
Expand Networks
        │
Ping Hosts
        │
Check SSH Port
        │
Generate Credential Matrix
        │
Spawn Worker Threads
        │
Authenticate with Paramiko
        │
Collect Successful Logins
        │
Generate Final Report
```

Each stage is isolated to reduce unnecessary SSH traffic and improve overall throughput.

---

# Network Discovery

SSH Finder accepts multiple host definitions including:

* Individual IP addresses
* Multiple comma-separated hosts
* CIDR ranges
* Host files

Example

```
192.168.1.10
192.168.1.20
192.168.1.0/24
10.0.0.0/16
```

CIDR ranges are expanded internally using Python's `ipaddress` module, allowing an entire subnet to be processed without external tooling.

---

# Reachability Filtering

Before authentication begins, SSH Finder optionally performs ICMP reachability testing.

Purpose:

* Remove offline systems
* Reduce authentication overhead
* Avoid unnecessary connection timeouts

Large host lists automatically use Python multiprocessing to perform ping operations in parallel.

```
Target Hosts
      │
      ▼
 Parallel Ping Pool
      │
      ▼
 Reachable Hosts Only
```

This significantly decreases execution time when scanning large internal networks.

---

# SSH Port Validation

Hosts that respond to ICMP are then tested for TCP connectivity.

By default:

```
TCP Port 22
```

The port is configurable.

Rather than immediately attempting authentication, SSH Finder first verifies that an SSH service is actually listening.

Benefits include:

* Lower connection latency
* Fewer failed authentication attempts
* Reduced unnecessary network traffic

---

# Credential Matrix Generation

After host filtering completes, SSH Finder builds every possible authentication combination.

Mathematically:

```
Hosts × Users × Passwords
```

Example

Hosts

```
10
```

Users

```
4
```

Passwords

```
25
```

Total authentication attempts

```
10 × 4 × 25

= 1000 SSH Sessions
```

This matrix is generated dynamically before execution begins.

---

# Concurrent Authentication Engine

Authentication attempts execute simultaneously using Python's `ThreadPoolExecutor`.

Each worker performs an independent SSH login attempt.

```
Worker 1
Worker 2
Worker 3
...
Worker N
```

Every worker:

1. Creates a Paramiko SSH client.
2. Connects to the target host.
3. Performs password authentication.
4. Records the result.
5. Closes the session.

No SSH sessions are reused, ensuring each attempt is isolated.

---

# Paramiko Integration

Authentication is handled entirely through Paramiko.

The client is configured to:

* Disable SSH agent authentication
* Disable private key discovery
* Authenticate using supplied credentials
* Automatically accept unknown host keys
* Apply configurable timeout values

This allows predictable password-based authentication without relying on the system SSH client.

---

# Performance Characteristics

Several optimizations reduce execution time:

### Parallel Ping

Large host sets are processed using multiprocessing.

### Threaded Authentication

Independent SSH sessions execute concurrently.

### Early Network Filtering

Offline hosts are removed before authentication begins.

### Port Verification

Closed SSH services are skipped.

### Configurable Thread Count

Worker limits can be adjusted to match available system resources.

---

# Logging System

SSH Finder supports multiple logging modes.

### Normal

Displays progress and successful authentications.

### Verbose

Outputs detailed connection information useful during troubleshooting.

### Quiet

Suppresses informational messages while preserving warnings and errors.

Logs are written both to the console and an optional log file.

---

# Report Generation

Upon completion, SSH Finder generates a structured summary including:

* Total authentication attempts
* Successful authentications
* Failed attempts
* Success percentage
* Valid host/user combinations
* SSH connection commands for successful hosts

Example

```
Authentication Report

Attempts:      1200

Successful:    14

Failed:        1186

Success Rate:  1.17%

Successful Credentials

192.168.1.15
User: admin

192.168.1.24
User: ubuntu
```

---


---

# Design Goals

* Fast concurrent execution
* Minimal external dependencies
* Cross-platform Python implementation
* Predictable authentication workflow
* Simple command-line interface
* Easily extensible architecture
* Deterministic reporting
* Scalable from single hosts to large subnets

---

# Security Notice

This software is intended solely for systems you own or are explicitly authorized to assess. Use against systems without permission may violate laws, regulations, or organizational policies. Always obtain appropriate authorization before performing authentication testing.
****
