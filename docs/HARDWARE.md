# What is known about the hardware
Unit: Volvo XC40 D3 2020, Sensus IHU 3.2, 30 December 2026. Everything here was measured on it by GeriProbe 1.0.1 or GeriOS 0.9.1, unless another source is named. **One unit.** It says nothing certain about the S60 B4, the S90 or the bench unit of 2019.

| | |
|---|---|
| System | Windows CE 7.0, build 2824; ARM, 4 cores reported |
| Memory | 2076 MB, about 1450 to 1500 MB free; 1024 MB of addresses for an app, half of them taken before it does anything |
| Graphics | PowerVR Rogue Hood, OpenGL ES 3.0 build 1.2.WINEC7@2829345 |
| Framebuffer | 768 x 1024; an app gets 748 x 856 at 10,56 in full view, 748 x 576 at 8,320 in the open tile |
| Page rate | 58 to 60 a second |
| External video textures | not offered: pictures go to plain textures, about 12 ms for a full one |
| Qt | files of version 5.1.0.0 |
| Radio's H.264 decoder | works for this app: `OMX.RENESAS.VIDEO.DECODER.H264`, Baseline and High, 748 x 856 at 60/s; NV12 (0x15), stride 768, 864 rows; 2 input buffers of 1.5 MB, 3 output buffers; first picture after 99 to 125 ms; closed without error after 7 of 7 tests |
| Software decoder | 748 x 856 at 30/s, at its limit; Baseline only |
| USB report, touch, themes, settings | work |

| Combination | 0.8.2 | 0.9.1 | 0.9.2 |
|---|---|---|---|
| XC40 D3 2020, IHU 3.2 | runs | runs, video verified | **not tried** |
| XC40 2019 bench unit | not known | not known | not tried |
| S60 B4 2020, IHU 3.2 | not known | not known | not tried; only after the XC40 went well |
| IHU 3.0 and others | not offered in the catalogue | | |

**Not known:** five minutes and longer; whether the decoder can be had while factory CarPlay or navigation use one; how long factory CarPlay needs after a test; behaviour in heat; the pixel buffer way; anything while driving, which is not to be tried.
