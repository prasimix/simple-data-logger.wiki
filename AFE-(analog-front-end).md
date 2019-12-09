Add here ideas and suggestions about AFE section. Multiple AFEs are proposed to address various functionality and each of them represents separate piggyback that is pluggable on the main PCB (where is DBE and power section located).

### Input protection

### Analog filtering, buffering, gain adjustment

### ADC
Thermocouple sensors requires high resolution ADC (e.g. 18-bit and more). Sampling rate is not so critical (e.g. below 1 KSPS).
Power analyzer requires simultaneous conversion. We're looking for sampling rate between 10 KSPS to 500 KSPS per channel.
Data logging should also benefit from simultaneous conversion (e.g. when power or energy is measured for battery, PV cells testing, etc.)
Multichannel simultaneous ADC contenders comes from TI, Analog and Maxim:

Ch | Res. | Inputs | Name | Sampling rate | Interface | Price | Other
-- | -- | -- | -- | -- | -- | -- | --
8 | 14 | Single-ended | MAX11048ECB+ | 250K | Parallel | [€10.88](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11056ECB%2b?qs=sGAEpiMZZMvTvDTV69d2QuOXfZQt%252BewshVj%252BOMKIEuk%3D)
8 | 16 | Differential/Pseudo-Differential | AD7761BSTZ | 256K | Parallel | [€11.11](https://hr.mouser.com/ProductDetail/Analog-Devices/AD7761BSTZ?qs=sGAEpiMZZMvTvDTV69d2Qpz%2FMr%252B2QZKwamP1lB6BQY4%3D) | Precision ac and dc performance, 97.7 dB dynamic range
8 | 16 | Single-ended | MAX11046BETN+ | 250K | Parallel | [€11.99](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11046BETN%2b?qs=sGAEpiMZZMvTvDTV69d2Qn2hPI3WDV%252BxN6xcAtIr5jk%3D)
6 | 16 | Single-ended | MAX11048ECB+  | 250K | Parallel | [€13.19](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11048ECB%2b?qs=sGAEpiMZZMvTvDTV69d2Qgv1pUYYbySiOC86zhoQx8I%3D)
8 | 16 | Single-ended | MAX11049ECB+ | 250K | Parallel | [€16.12](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11049ECB%2b?qs=sGAEpiMZZMvTvDTV69d2Qgv1pUYYbySiqjXbGjtb47Y%3D)


### DAC

### Switches