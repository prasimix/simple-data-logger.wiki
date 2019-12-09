# Project objective

Make a simple data logger with up to 8 digital inputs, 4 to 8 analog inputs. Additionally, it should have several digital and analog outputs. A/D converter should be of 16-bit resolution or higher in order to be able to measure small signals such as those from TC probes.

Perhaps this module could be "modular" itself: i.e. that it can accept AFE for various purposes. The AFE module could be a piggybacked on the main PCB which contains A/D, D/A, power supply and DIB communication. MCU/FPGA and memory buffer could also resides on the main PCB. 
Possible AFE modules:
* 8- or 16-ch thermocouple inputs
* 8- or 16-ch bipolar analog inputs
* 8-ch isolated unipolar or bipolar analog inputs
* 8 or 16 digital inputs
* 2 x voltage monitor + 2 x dual-range current monitor non-isolated groups
* 2 x voltage monitor + 2 x dual-range current monitor isolated groups (1 x voltage, 1 x dual-range current)

