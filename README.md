# Hi, I'm Edmundo Albarracín 👋

**Telecommunications Engineer | Systems & Network Observability | FPGA / DSP**

I'm pursuing a Double Master's Degree in Telecommunication Engineering and Cybersecurity at the University of Alcalá (Madrid, Spain). I enjoy building and validating systems where networks, software, digital hardware and operational reliability meet.

Previously, I completed a Telecommunications Engineering internship at Scalian Spain (May–November 2026), working on railway telecommunications, systems verification and validation, and technical documentation.

[LinkedIn](https://www.linkedin.com/in/edmundo-albarracin/) · [NetPulse](https://github.com/edmundito012/netpulse-network-observability-platform) · [FPGA OFDM](https://github.com/edmundito012/fpga-16qam-ofdm-transceiver)

## Featured engineering projects

### [NetPulse — Network Observability & Incident Management](https://github.com/edmundito012/netpulse-network-observability-platform)

A network observability platform that turns infrastructure signals into operational context.

- ICMP/SNMP monitoring, latency, packet loss and availability.
- Alert detection, deduplication, incident management and explainable correlation.
- JWT/RBAC, PostgreSQL persistence, WebSocket updates and Prometheus metrics.
- Automated tests, Docker-based development, CI with GitHub Actions, CodeQL and dependency monitoring.

**Stack:** Python · FastAPI · PostgreSQL · Docker · Prometheus · SNMP · ICMP

### [FPGA 16-QAM OFDM Transceiver](https://github.com/edmundito012/fpga-16qam-ofdm-transceiver)

An academic digital baseband communications chain, from image data to reconstructed bytes, implemented in VHDL using Vivado FFT/IFFT and CORDIC IPs.

- Integrated XSim regression: 43 OFDM frames, 172 pilots, 1,024/1,024 bytes recovered.
- 0 observed bit errors out of 8,192 in the simulated +0.35 rad phase channel.
- 8/8 vendor-independent GHDL testbenches passed in CI.
- Three fresh CSV traces reproduced the archived data byte for byte; BER and timing/resource results documented.

**Stack:** VHDL · Vivado · MATLAB · GHDL · Tcl · GitHub Actions

[Engineering case study](https://github.com/edmundito012/fpga-16qam-ofdm-transceiver/blob/main/docs/engineering-validation.md) · [Pre-release v0.1.0](https://github.com/edmundito012/fpga-16qam-ofdm-transceiver/releases/tag/v0.1.0)

*Results are from simulation; physical FPGA/RF validation is not yet demonstrated.*

### [University App](https://github.com/edmundito012/university-app)

University management web application for students, teachers, subjects and grades. Angular frontend, Spring Boot backend and JWT authentication.

### SDN Network Automation Lab (academic)

Tree and spine-leaf topology experiments using Python, Ryu, OpenFlow 1.3, Mininet and Docker. Offline policy validation and both automated emulation jobs passed.

### Wavelet & Fourier Signal Processing (Bachelor's thesis)

Reproducible Python experiments with ECG denoising, time-frequency analysis and transform-domain image compression. Unit tests, synthetic-data CI and external-data reproduction passed. Research experiments, not clinical validation.

*Academic repositories remain private while publication permissions are reviewed.*

## Technical toolkit

| Area | Technologies and concepts |
|---|---|
| Systems & networking | Linux, TCP/IP, IPv4/IPv6, OSPF, SNMP, ICMP, Wireshark, VoIP/SIP |
| Software & automation | Python, FastAPI, Java, Spring Boot, Bash, REST APIs, WebSockets |
