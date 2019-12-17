Add here ideas and suggestions about AFE section. Multiple AFEs are proposed to address various functionality and each of them represents separate piggyback that is pluggable on the main PCB (where is DBE and power section located).

### Input protection

### Analog filtering, buffering, gain adjustment

### ADC
Thermocouple sensors requires high resolution ADC (e.g. 18-bit and more). Sampling rate is not so critical (e.g. below 1 KSPS).
Power analyzer requires simultaneous conversion. We're looking for sampling rate between 10 KSPS to 500 KSPS per channel.
Data logging should also benefit from simultaneous conversion (e.g. when power or energy is measured for battery, PV cells testing, etc.)
Multichannel simultaneous ADC contenders comes from TI, Analog and Maxim:

Ch | Res. | Inputs | Name | Sampling rate [SPS] | Interface | Price 
-- | -- | -- | -- | -- | -- | -- 
8 | 24 | Differential/Single-Ended | AD7779ACPZ | 16K | SPI | [€8.82](https://hr.mouser.com/ProductDetail/Analog-Devices/AD7779ACPZ?qs=sGAEpiMZZMvTvDTV69d2QoIMHehgkbmswLCUTk0UP3g%3D)
8 | 24 | Differential/Pseudo-Differential | ADS131E08SPAG | 64K | SPI | [€10.53](https://hr.mouser.com/ProductDetail/Texas-Instruments/ADS131E08SPAG?qs=sGAEpiMZZMvTvDTV69d2QtlLQbhuLCKBweLChbvfNtc%3D)
8 | 14 | Single-ended | MAX11048ECB+ | 250K | Parallel | [€10.88](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11056ECB%2b?qs=sGAEpiMZZMvTvDTV69d2QuOXfZQt%252BewshVj%252BOMKIEuk%3D)
8 | 16 | Differential/Pseudo-Differential | AD7761BSTZ | 256K | Parallel | [€11.11](https://hr.mouser.com/ProductDetail/Analog-Devices/AD7761BSTZ?qs=sGAEpiMZZMvTvDTV69d2Qpz%2FMr%252B2QZKwamP1lB6BQY4%3D)
8 | 16 | Single-ended | MAX11046BETN+ | 250K | Parallel | [€11.99](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11046BETN%2b?qs=sGAEpiMZZMvTvDTV69d2Qn2hPI3WDV%252BxN6xcAtIr5jk%3D)
8 | 16 | Single-Ended | ADS1178IPAPT | 52K | SPI | [€12.79](https://hr.mouser.com/ProductDetail/Texas-Instruments/ADS1178IPAPT?qs=sGAEpiMZZMvTvDTV69d2QoXhDiyqwrr10ReHdOe3F1I%3D)
6 | 16 | Single-ended | MAX11048ECB+  | 250K | Parallel | [€13.19](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11048ECB%2b?qs=sGAEpiMZZMvTvDTV69d2Qgv1pUYYbySiOC86zhoQx8I%3D)
8 | 16 | Single-ended | MAX11049ECB+ | 250K | Parallel | [€16.12](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11049ECB%2b?qs=sGAEpiMZZMvTvDTV69d2Qgv1pUYYbySiqjXbGjtb47Y%3D)

Ch | Res. | Inputs | Name | Sampling rate [SPS] | Interface | Price 
-- | -- | -- | -- | -- | -- | -- 
1 | 24 | Differential/Single-Ended | MAX11200EEE+ | 480 | SPI+4xGPIO | [€2.81](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11200EEE%2b?qs=sGAEpiMZZMvTvDTV69d2QoFZUXoSN7HGlTg%2FofykXV8%3D)
1 | 24 | Differential/Single-Ended | MAX11210EEE+ | 480 | SPI+4xGPIO | [€3.02](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX11210EEE%2b?qs=sGAEpiMZZMvTvDTV69d2QoFZUXoSN7HGSC7pW7Myads%3D)

### DAC

### Switches
Inputs | Outputs | Name | Price 
-- | -- | -- | -- 
4 | 1 | MAX4782EUE+ | [€2.51](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX4782EUE%2b?qs=sGAEpiMZZMtOXy69nW9rM7v8T7cI74DzFjs8rGVqqeo%3D)
8 | 1 | MAX4781EUE+ | [€2.51](https://hr.mouser.com/ProductDetail/Maxim-Integrated/MAX4781EUE%2b?qs=sGAEpiMZZMtOXy69nW9rM7v8T7cI74Dzko0KBGgJ8uc%3D)
