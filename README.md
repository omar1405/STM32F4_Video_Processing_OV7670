# STM32F4 + OV7670: video edge detection (not finished)

A planned project from February 2023: capture video from an OV7670 camera module on the STM32F407VG Discovery board and run a Sobel edge detector on the frames. It was not finished, and this repository holds only this README.

The edge detection itself is done in hardware in these repositories:

- [sobel-filter-3x3](https://github.com/omar1405/sobel-filter-3x3): a streaming Sobel edge detector in Verilog.
- [image-filter-pipeline](https://github.com/omar1405/image-filter-pipeline): median, Gaussian and Sobel filters in any order.
- [stochastic-sobel-edge-detection](https://github.com/omar1405/stochastic-sobel-edge-detection): my BEng thesis, binary versus stochastic-computing edge detection.

---

Omar Elsayed · [omarelsayed1.com](https://omarelsayed1.com)
