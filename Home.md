Welcome to the MCL-DSP8x8 wiki!

# Description
## Background
The MCL-DSP8x8 is a an audio DSP (Digital Signal Processor) with eight channels of analog input and eight channels of analog output.
While the primary goal is to be used in a home theater application, it is intended to be compatible with automotive 12V audio and professional audio applications.

## Specifications:
* ESP32-S3 as host with Bluetooth Low Energy for updating settings
* ADAU1452 for DSP operations
* AK4619VN for conversion between analog and digital domains
* Eight channels of input
* Eight channels of output
* Default bit depth and sample rate of 24-bit/48kHz
* Theoretical max of 24-bit/192kHz and 32-bit/192kHz on input and output respectively - requires modified firmware
* Nominal 12V DC input, with range of around 5V to 36V to be verified