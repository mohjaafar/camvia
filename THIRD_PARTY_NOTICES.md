# Third-party software in Camvia

Camvia is proprietary software that uses the open-source components below.
Each keeps its own license; full license texts are in the `_internal` folder
of the installation (the `*.dist-info/LICENSE*` files) or at the links given.

| Component | License | Notes |
| --- | --- | --- |
| softcam (virtual camera, renamed "Camvia Camera") | MIT | https://github.com/tshino/softcam, includes Microsoft DirectShow BaseClasses (MIT) |
| FFmpeg (libavcodec, libavformat, libavutil, libswscale, libswresample …) | **LGPL v2.1 or later** | see "FFmpeg" below |
| PyAV | BSD-3-Clause | https://github.com/PyAV-Org/PyAV |
| aiortc, aioice, pylibsrtp | BSD-3-Clause | https://github.com/aiortc |
| libsrtp | BSD-3-Clause | bundled in pylibsrtp |
| OpenSSL | Apache-2.0 | bundled in cryptography / pylibsrtp |
| libvpx, libopus | BSD-3-Clause | used by FFmpeg / aiortc |
| aiohttp, yarl, multidict, frozenlist, aiosignal | Apache-2.0 | |
| cryptography, pyOpenSSL, google-crc32c | Apache-2.0 / BSD | |
| NumPy | BSD-3-Clause | |
| Pillow | MIT-CMU (HPND) | |
| qrcode | BSD | |
| pyee, ifaddr, cffi | MIT | |
| dnspython | ISC | |
| Python, Tcl/Tk | PSF-2.0, Tcl/Tk license | |
| PyInstaller bootloader | GPL-2.0 with the PyInstaller exception (allows proprietary apps) | |

## FFmpeg (LGPL)

Camvia uses FFmpeg libraries licensed under the GNU Lesser General Public
License v2.1 or later. They are built **without** `--enable-gpl` and without
`--enable-nonfree`; the exact build configuration is in
`_internal/ffmpeg-buildconf.txt`. The libraries are separate DLL files that you
may replace with your own compatible builds. The FFmpeg source code is
available from https://ffmpeg.org and the conda-forge recipe used for the
build from https://github.com/conda-forge/ffmpeg-feedstock. On request we will
send you the corresponding source code for at least three years:
camvia.support@gmail.com.

The GNU LGPL v2.1 text: https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

## Trademarks

iPhone is a trademark of Apple Inc., registered in the U.S. and other
countries. Zoom, Microsoft Teams and Google Meet are trademarks of their
respective owners. Camvia is not affiliated with or endorsed by them.
