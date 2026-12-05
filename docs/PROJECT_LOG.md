# PHANTOM — canonical project log

## 2026-12-05 — Foundation

Origin: discussion of image metadata inspection expanded into a cross-platform professional toolkit and a proposed JavaFX digital steganography and forensics studio. Scope includes every named utility in the conversation, retaining cross-category references. Catalog is an inventory, not a tested installation manifest. Legacy, generic and ambiguous entries require verification. Use authorized samples and preserve original evidence and provenance; do not treat missing metadata as proof of authenticity.

## Master software catalog

### 1. Image and metadata

| Tool | Purpose |
|---|---|
| ExifTool | metadata inspection and editing |
| ImageMagick | batch image processing |
| digiKam | photo management |
| GIMP | raster editing |
| Krita | painting and layers |
| Darktable | RAW processing |
| RawTherapee | RAW development |
| Inkscape | vector graphics |
| pngquant | lossy PNG optimization |
| OptiPNG | lossless PNG optimization |
| JPEGoptim | JPEG optimization |
| Exiv2 | metadata |
| Hugin | panoramas |
| Upscayl | AI upscaling |
| C2PA Tool | provenance verification |
| Adobe Content Authenticity Inspect | credential inspection |
| Exif Pilot | metadata GUI |
| XnView MP | image management |

### 2. Video and audio

| Tool | Purpose |
|---|---|
| FFmpeg | media processing |
| MediaInfo | media inspection |
| HandBrake | transcoding |
| MKVToolNix | MKV containers |
| Audacity | audio editing |
| LosslessCut | lossless cutting |
| Shutter Encoder | media conversion |
| Kdenlive | video editing |
| OBS Studio | recording |
| yt-dlp | authorized media downloads |
| VLC | playback |
| Subtitle Edit | subtitles |
| Sonic Visualiser | spectral analysis |
| SoX | audio processing |

### 3. Files and documents

| Tool | Purpose |
|---|---|
| file | file type identification |
| xxd | hex inspection |
| ImHex | binary analysis |
| GHex | hex editor |
| Binwalk | embedded file signatures |
| strings | printable strings |
| hexdump | raw bytes |
| Beyond Compare | file comparison |
| Meld | directory comparison |
| 7-Zip | archives |
| fdupes | duplicates |
| Czkawka | duplicates and similar images |
| Tree | directory tree |
| ripgrep | text search |
| fd | file search |
| jq | JSON |
| Pandoc | document conversion |
| qpdf | PDF structure |
| PDF Arranger | PDF pages |
| Tesseract | OCR |
| gedit | text editor |

### 4. System diagnostics

| Tool | Purpose |
|---|---|
| btop | resource monitor |
| htop | process monitor |
| Fastfetch | system information |
| CPU-X | hardware information |
| Hardinfo2 | hardware benchmarks |
| Psensor | temperatures |
| lm-sensors | sensor readings |
| smartmontools | drive health |
| GSmartControl | drive health GUI |
| nvtop | GPU monitoring |
| nvidia-smi | NVIDIA diagnostics |
| iotop | disk activity |
| lsof | open files |
| strace | system calls |
| ltrace | library calls |
| sysstat | performance metrics |
| ncdu | disk usage |
| Baobab | disk usage GUI |
| Stacer | system maintenance |
| stress-ng | stress tests |

### 5. Networking

| Tool | Purpose |
|---|---|
| Wireshark | packet analysis |
| Nmap | authorized network discovery |
| tcpdump | packet capture |
| TShark | CLI packet analysis |
| curl | HTTP requests |
| Wget | downloads |
| HTTPie | HTTP client |
| MTR | route diagnostics |
| Traceroute | network routes |
| dig | DNS |
| Whois | registration information |
| RDAP | registration protocol clients |
| iPerf3 | throughput |
| Nethogs | per-process traffic |
| iftop | bandwidth |
| Bandwhich | network utilization |
| OpenSSL | TLS and cryptography |
| Termshark | terminal packet analysis |
| Angry IP Scanner | authorized discovery |
| ss | sockets |
| ethtool | Ethernet |

### 6. Reverse engineering

| Tool | Purpose |
|---|---|
| Ghidra | decompilation |
| ImHex | binary analysis |
| Cutter | reverse engineering GUI |
| IDA Free | disassembly |
| radare2 | binary analysis |
| Rizin | binary analysis |
| GDB | debugging |
| LLDB | debugging |
| JADX | Android decompilation |
| CFR | Java decompilation |
| JD-GUI | JAR inspection |
| ILSpy | .NET decompilation |
| dnSpyEx | .NET debugging |
| APKTool | Android resources |
| Autopsy | forensics |
| The Sleuth Kit | filesystem analysis |
| Volatility 3 | memory analysis |
| Detect It Easy | executable identification |
| readelf | ELF inspection |
| objdump | object inspection |
| Kaitai Struct | binary format parsing |

### 7. Privacy and security

| Tool | Purpose |
|---|---|
| KeePassXC | password vault |
| VeraCrypt | encrypted volumes |
| Cryptomator | cloud file encryption |
| GnuPG | encryption and signatures |
| Kleopatra | certificate management |
| MAT2 | privacy metadata sanitization |
| Metadata Cleaner | metadata GUI |
| ClamAV | malware scanning |
| Lynis | security audit |
| Fail2ban | authentication protection |
| UFW | firewall |
| GUFW | firewall GUI |
| AppArmor | access restrictions |
| age | file encryption |
| AIDE | integrity monitoring |
| Trivy | dependency and container scanning |
| OWASP ZAP | authorized web testing |

### 8. Storage and recovery

| Tool | Purpose |
|---|---|
| GParted | partitions |
| GNOME Disks | drive management |
| TestDisk | partition recovery |
| PhotoRec | file recovery |
| GNU ddrescue | damaged drive imaging |
| Clonezilla | disk cloning |
| Rescuezilla | disk images |
| Ventoy | multiboot USB |
| balenaEtcher | bootable media |
| Timeshift | snapshots |
| Restic | encrypted backups |
| BorgBackup | deduplicated backups |
| rsync | synchronization |
| Rclone | cloud storage |
| FreeFileSync | folder synchronization |
| Syncthing | peer synchronization |
| KDE Connect | phone integration |

### 9. Terminal

| Tool | Purpose |
|---|---|
| tmux | persistent sessions |
| tldr | command examples |
| bat | file viewer |
| eza | directory listing |
| fzf | fuzzy search |
| zoxide | directory navigation |
| Fish | shell |
| Zsh | shell |
| Starship | prompt |
| Midnight Commander | file manager |
| Yazi | file manager |
| Ranger | file manager |
| Neovim | editor |
| Micro | editor |
| ShellCheck | shell validation |
| shfmt | shell formatting |
| Duf | disk usage |
| Procs | process listing |
| Hyperfine | benchmarks |
| Watch | repeat commands |
| entr | file change execution |

### 10. DevOps

| Tool | Purpose |
|---|---|
| OpenSSH | remote access |
| Cockpit | server GUI |
| Docker | containers |
| Docker Compose | multi-container apps |
| Portainer | container GUI |
| Podman | containers |
| Ansible | automation |
| Terraform | infrastructure as code |
| OpenTofu | infrastructure as code |
| Kubernetes | orchestration |
| k9s | Kubernetes TUI |
| Helm | Kubernetes packages |
| Jenkins | CI/CD |
| Grafana | dashboards |
| Prometheus | metrics |
| Loki | logs |
| Netdata | monitoring |
| Uptime Kuma | availability |
| Nginx | reverse proxy |
| Apache | web server |
| Caddy | HTTPS web server |
| HAProxy | load balancing |
| FileZilla | file transfer |
| Remmina | remote desktop |
| RustDesk | remote desktop |

### 11. Development

| Tool | Purpose |
|---|---|
| IntelliJ IDEA | Java IDE |
| Visual Studio Code | editor |
| DBeaver | database GUI |
| pgAdmin | PostgreSQL |
| DataGrip | database IDE |
| Bruno | API testing |
| Postman | API testing |
| Insomnia | API testing |
| Git | version control |
| GitHub CLI | GitHub commands |
| Lazygit | Git TUI |
| GitKraken | Git GUI |
| VisualVM | JVM profiling |
| Java Flight Recorder | JVM events |
| JDK Mission Control | JVM analysis |
| JMeter | load testing |
| k6 | load testing |
| SonarQube | code quality |
| PlantUML | diagrams |
| draw.io | diagrams |

### 12. Windows

| Tool | Purpose |
|---|---|
| Microsoft Sysinternals Suite | diagnostics |
| Process Explorer | processes |
| Process Monitor | system activity |
| Autoruns | startup |
| TCPView | connections |
| RAMMap | memory |
| Everything | file search |
| PowerToys | productivity |
| WinDirStat | disk usage |
| WizTree | disk usage |
| HWiNFO | hardware |
| CPU-Z | CPU |
| GPU-Z | GPU |
| CrystalDiskInfo | drive health |
| CrystalDiskMark | benchmarks |
| Windows Terminal | terminal |
| WSL2 | Linux environment |
| WinSCP | SFTP |
| Revo Uninstaller | uninstallation |
| Rufus | bootable USB |

### 13. Image steganography

| Tool | Purpose |
|---|---|
| OpenStego | file hiding and watermarking |
| Steghide | image and audio steganography |
| Stegano | Python LSB research |
| SilentEye | media steganography |
| OpenPuff | multimedia steganography |
| OutGuess | JPEG steganography |
| JSteg | JPEG coefficients |
| F5 Steganography | JPEG frequency research |
| SteganoGAN | neural research |
| S-Tools | legacy steganography |
| CloackedPixel | PNG research (spelling as discussed, verify) |
| Image Steganography / Image Steganography Online | browser image-in-image |
| StegOnline | bit planes |

### 14. Channels and forensic imaging

| Tool | Purpose |
|---|---|
| StegSolve | RGB alpha and bit planes |
| StegOnline | pixel analysis |
| Aperi'Solve | automated analysis |
| Forensically | image manipulation analysis |
| ImageJ / Fiji | scientific imaging |
| GIMP | channel decomposition |
| Krita | layers |
| ImageMagick | channel transforms |
| Steganabara | legacy transformations |
| Photoshop | channels and masks |
| OpenCV | computer vision |
| MATLAB | numerical processing |
| GNU Octave | numerical analysis |
| napari | multidimensional visualization |

### 15. Steganalysis

| Tool | Purpose |
|---|---|
| zsteg | PNG/BMP analysis |
| StegoVeritas | automated investigation |
| Aletheia | statistical analysis |
| StegExpose | LSB detection |
| Stegdetect | legacy JPEG detection |
| Stegseek | authorized recovery |
| StegSpy | legacy detection |
| Stego Toolkit | Docker collection |
| JPEGsnoop | JPEG analysis |
| JPEGSuite | research reference identity to verify |
| pngcheck | PNG chunks |
| jpeginfo | JPEG integrity |
| ExifTool | metadata |
| C2PA Tool | provenance |
| Binwalk | embedded files |
| ImHex | hex analysis |

### 16. Optical encoding

| Tool | Purpose |
|---|---|
| StegOnline | bit planes |
| Image Steganography Online | image-in-image |
| GIMP | mask composition |
| ImageMagick | mathematical composition |
| OpenCV | pixel encoding |
| Stereogram Generator | generic tool category |
| Stereogram Maker | generic tool category |
| QRencode | QR generation |
| ZBar | barcode decoding |
| ZXing | barcode library |
| Blender | anamorphosis |
| Inkscape | vector illusions |
| Processing | visual programming |
| p5.js | visual patterns |
| MATLAB | visual cryptography |

### 17. Audio steganography

| Tool | Purpose |
|---|---|
| DeepSound | audio concealment |
| Sonic Visualiser | spectrograms |
| Audacity | waveforms |
| Steghide | audio steganography |
| SilentEye | media |
| OpenPuff | media |
| Spectrology | image-to-audio |
| Photosounder | image and sound |
| Coagula | image synthesis |
| RX Audio Editor | spectral analysis |
| SoX | signal processing |
| FFmpeg | audio transforms |
| GNU Radio | signal processing |
| Librosa | audio analysis |
| Spek | spectra |
| MATLAB | signal research |

### 18. Video forensics

| Tool | Purpose |
|---|---|
| FFmpeg | frames |
| OpenCV | frame analysis |
| VapourSynth | scripted processing |
| AviSynth+ | frame processing |
| OpenPuff | multimedia |
| MediaInfo | streams |
| MKVToolNix | containers |
| GPAC / MP4Box | MP4 structure |
| Bento4 | MP4 analysis |
| ExifTool | metadata |
| ImageJ | image sequences |
| Amped FIVE | commercial video forensics |
| Amped Authenticate | commercial image forensics |

### 19. Text and Unicode

| Tool | Purpose |
|---|---|
| SNOW / Stegsnow | whitespace steganography |
| Snowdrop | text watermarking |
| Unicode Steganography | generic invisible character technique |
| ZeroSteg | zero-width encoding (verify project) |
| CyberChef | encoding |
| BabelMap | Unicode inspection |
| Unicode Character Inspector | generic inspection tool |
| FontForge | fonts |
| GNU diff | text comparison |
| xxd | bytes |

### 20. Watermarking and provenance

| Tool | Purpose |
|---|---|
| OpenStego | watermarks |
| Digimarc | commercial watermarking |
| invisible-watermark | Python research |
| TrustMark | research watermarking |
| StegaStamp | neural research |
| HiDDeN | information hiding research |
| C2PA Tool | signature verification |
| Adobe Content Authenticity | credentials |
| ImageMagick | visible marks |
| GIMP | visible marks |
| FFmpeg | video marks |
| StirMark | legacy robustness research |

### 21. Binary forensics

| Tool | Purpose |
|---|---|
| Binwalk | signatures |
| ImHex | binary data |
| Foremost | file carving |
| Scalpel | file carving |
| PhotoRec | recovery |
| bulk_extractor | disk image analysis |
| Autopsy | forensics |
| The Sleuth Kit | filesystem |
| DFF | legacy forensic framework |
| Kaitai Struct | parsing |
| 010 Editor | binary templates |
| HxD | Windows hex |
| Bless | Linux hex |
| xxd | hex |
| GNU strings | printable data |
| pngcheck | PNG |
| qpdf | PDF |
| MuPDF | PDF |
| peepdf | PDF research |
| oletools | Office analysis |
| Didier Stevens Suite | document analysis |
| YARA | pattern matching |

### 22. Encoding and cryptography

| Tool | Purpose |
|---|---|
| CyberChef | data transforms |
| CrypTool 2 | education |
| JCrypTool | Java crypto education |
| dCode | classical ciphers |
| Ciphey | encoding identification |
| HashID | hash formats |
| Name-That-Hash | hash formats |
| Hashcat | authorized password auditing |
| John the Ripper | authorized auditing |
| OpenSSL | cryptography |
| GnuPG | signatures |
| SageMath | mathematics |
| SymPy | symbolic mathematics |
| Cryptii | encoding |

### 23. Programming libraries

| Tool | Purpose |
|---|---|
| Java ImageIO | image IO |
| BufferedImage | pixels |
| TwelveMonkeys ImageIO | formats |
| Apache Commons Imaging | metadata |
| metadata-extractor | metadata |
| JavaCV | computer vision |
| BoofCV | vision |
| ZXing | barcodes |
| Bouncy Castle | cryptography |
| JTransforms | FFT |
| Apache Commons Math | mathematics |
| Pillow | images |
| NumPy | arrays |
| SciPy | scientific computing |
| scikit-image | image analysis |
| OpenCV | vision |
| PyWavelets | wavelets |
| PyTorch | neural research |
| TensorFlow | machine learning |
| Librosa | audio |

### 24. Supporting runtimes and resources

| Tool | Purpose |
|---|---|
| APT | Ubuntu packages |
| Java / default-jre | Java runtime |
| Python 3 / venv | isolated Python |
| Ruby / RubyGems | ruby utilities |
| Ruby dev | build headers |
| Awesome Linux Software | catalog |
| Awesome CLI Apps | catalog |
| Awesome Sysadmin | catalog |
| Awesome Selfhosted | catalog |
| Flathub | applications |
| Ubuntu Packages | package lookup |

## Technical curriculum

1. Binary and hex
2. RGB/RGBA/HSV/HSL/LAB/CMYK
3. Image formats
4. EXIF/IPTC/XMP/C2PA
5. Colour and alpha channels
6. Bit planes
7. LSB fundamentals
8. Text-in-image
9. Image-in-image
10. File-in-image
11. JPEG DCT
12. Fourier transforms
13. Frequency-domain research
14. Audio waveforms
15. Spectrogram encoding
16. Video frames and containers
17. Unicode and whitespace
18. Visual cryptography
19. Optical illusions and anamorphosis
20. Watermarks
21. Signatures
22. File carving
23. Statistical steganalysis
24. Machine-learning steganalysis
25. Forensic investigation
26. Custom Java utilities
27. JavaFX laboratory

## Proposed PHANTOM architecture

Local-first Java 21 / JavaFX / Gradle (proposal, not yet approved). Modules: metadata and provenance inspector; hex editor; RGB/RGBA bit-plane explorer; channel and layer analyzer; image comparison; spectrogram viewer; optical decoder; file format inspector; cryptographic laboratory; tool registry and report export. Use original files read-only by default, explicit derived outputs, SHA-256 hashes and reproducible synthetic fixtures. Treat external tools as optional isolated adapters. No claim of universal steganography detection.

## Global To-Do

- [ ] Verify each catalog entry, official URL, licensing, current maintenance, OS support and package name.
- [ ] Identify Ubuntu release and Windows compatibility; create tested installation manifests.
- [ ] Decide architecture and license.
- [ ] Bootstrap Gradle/JavaFX, CI and synthetic fixture corpus.
- [ ] Implement read-only metadata and file identification MVP.
- [ ] Add channel and bit-plane views, hex inspection and report export.
- [ ] Add audio, video, optical and statistical analysis modules.
- [ ] Add controlled educational encoding experiments and regression tests.

## Status

To verify: all installation and compatibility claims. Implemented now: documentation foundation only. Implementing next: architecture decision and read-only MVP. TODO: all application code. Future log updates must append dated entries; preserve prior decisions and catalog entries.
