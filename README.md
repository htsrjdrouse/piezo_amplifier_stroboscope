# Piezoelectric Dispensing System

A high-performance, open-source solution for precise piezoelectric inkjet dispensing, integrating high-voltage amplification with microsecond-accurate synchronization for advanced droplet control and visualization. This system is designed for researchers, engineers, and hobbyists working on microfluidics, 3D printing, or other precision dispensing applications.

## Overview

The Piezoelectric Dispensing System combines a **100V piezoelectric amplifier**, a **Teensy-based microcontroller platform**, and **high-speed droplet visualization** to enable precise control over inkjet nozzles. The system supports custom waveform generation (e.g., square waves or user-defined patterns) and synchronizes with external devices like flashing LEDs or cameras for real-time droplet imaging. It is compatible with any microcontroller featuring a DAC pin, such as Arduino or Teensy, making it highly versatile for various applications.

### Key Features
- **High-Voltage Amplification**: Drives piezoelectric inkjet nozzles with up to 100V for precise droplet dispensing.
- **Flexible Waveform Control**: Generate square waves or custom waveforms to tailor droplet behavior.
- **Microsecond Synchronization**: Integrates with high-speed LED flash and Arducam cameras for accurate droplet visualization.
- **Microcontroller Compatibility**: Works seamlessly with Arduino, Teensy, or any DAC-enabled microcontroller.
- **Open-Source Design**: Complete bill of materials (BOM) and design specs available for DIY assembly.

## Hardware Components

### Amplifier Board (HTS4 Rev A)

The amplifier board is built around the Teensy 3.2 microcontroller and includes components like the OPA454 high-voltage op-amp, capable of delivering up to 100V.

![Teensy Amplifier Board](images/teensy_amplifier_brd.png)

**Key Components:**
- **Teensy 3.2**: Microcontroller for precise waveform generation
- **OPA454A Op-Amp**: High-voltage amplifier for driving piezoelectric nozzles
- **Murata Capacitors**: High-quality capacitors for stable operation
- **Panasonic Resistors**: Precision resistors for accurate signal conditioning
- **Terminal Strips**: Easy interfacing with external devices

### Power Supply Board (HTS3 Rev B)

The power supply board provides stable power for high-voltage operation, featuring dual Mean Well power supplies and safety components.

![Power Supply Board](images/powersuppy_brd.png)

**Key Components:**
- **Mean Well RS-15-48**: 48V power supply (2x units)
- **Mean Well IRM-01-3.3**: 3.3V power supply
- **MUR460G Diodes**: Circuit protection (600V 4A)
- **Safety Fuse**: 0.5A slow-blow fuse with holder
- **Test Points**: Facilitates debugging and performance testing

### Stroboscope System

The stroboscope system enables high-speed droplet visualization by synchronizing LED flash with droplet formation for precise imaging and analysis.

![Stroboscope](images/stroboscope.png)

**Arducam Housing Components:**

![Arducam Base Case](images/arducam_basecase.png) | ![Arducam Base Case Cover](images/arducam_basecase_cover.png) | ![Arducam Attach Stem](images/arducam_basecase_attachstem.png)
|:---:|:---:|:---:|
[`arducam_basecase.stl`](stl/arducam_basecase.stl) | [`arducam_basecase_cover.stl`](stl/arducam_basecase_cover.stl) | [`arducam_basecase_attachstem.stl`](stl/arducam_basecase_attachstem.stl)

**Stroboscope Assembly Components:**

![Stroboscope Miuzei Back](images/stroboscope_miuzei_back.png) | ![Stroboscope Miuzei Mirror](images/stroboscope_miuzei_mirror.png)
|:---:|:---:|
[`stroboscope_miuzei_back.stl`](stl/stroboscope_miuzei_back.stl) | [`stroboscope_miuzei_mirror.stl`](stl/stroboscope_miuzei_mirror.stl)

### Piezoelectric Nozzle Mounting

Multiple mounting solutions for different piezoelectric dispensers and experimental setups.

![Pipette Tip Mounting Assembly](images/piezo_mounting_assy.png)

**GeSiM Nano-Plotter Compatible Mounts:**

![GeSiM Mount Lego Slot](images/gesim_mount_lego_slot.png) | ![GeSiM Mount Slot Lego](images/gesim_mount_slot_lego.png) | ![Miuzei Camera Breadboard Mount](images/miuzei_camera_breadboard_screwstub_gesimtip.png)
|:---:|:---:|:---:|
[`gesim_mount_lego_slot.stl`](stl/gesim_mount_lego_slot.stl) | [`gesim_mount_slot_lego.stl`](stl/gesim_mount_slot_lego.stl) | [`miuzei_camera_breadboard_screwstub_gesimtip.stl`](stl/miuzei_camera_breadboard_screwstub_gesimtip.stl)
Modular mounting interface | Alternative mounting configuration | Integrated camera and dispenser mount

## Schematic

![90V Schematic](images/90schematic.png)

## Bills of Materials

### Amplifier Board (HTS4) Parts List

| Description | Ref | QTY | Part Number | Manufacturer/Supplier | Cost ea. | Total |
|-------------|-----|-----|-------------|----------------------|----------|-------|
| PCB | NA | 1 | HTS4 Rev A | PAD | $25.00 | $25.00 |
| Op-Amp | A1 | 1 | OPA454A/DDA | Texas Instruments/Digi-Key | $6.38 | $6.38 |
| Capacitor | C2 | 1 | GRM21AR72A224KAC5K (0.22µF 100V X7R 10%) | Murata/Digi-Key | $0.15 | $0.15 |
| Capacitor | C1 | 1 | GRM21BR71H104KA01L (0.1µF 50V X7R 10%) | Murata/Digi-Key | $0.05 | $0.05 |
| Resistor | R3 | 1 | ERJ-6ENF2204V (0805 2.2MΩ 1%) | Panasonic/Digi-Key | $0.02 | $0.02 |
| Resistor | R1 | 1 | ERJ-6ENF4751V (0805 4.75kΩ 1%) | Panasonic/Digi-Key | $0.02 | $0.02 |
| Resistor | R2 | 1 | ERJ-6ENF1213V (0805 121kΩ 1%) | Panasonic/Digi-Key | $0.02 | $0.02 |
| Terminal Strip | TS4,5,6,7 | 4 | TSW-114-23-L-S-LL | Samtec | $0.83 | $3.32 |
| Terminal Strip | TS2,3 | 2 | TSW-105-23-L-S-LL | Samtec | $0.34 | $0.68 |
| Terminal Strip | TS1 | 1 | TSW-106-23-L-S-LL | Samtec | $0.39 | $0.39 |
| Test Point | NA | 2 | 1249 | Keystone/Digi-Key | $0.14 | $0.28 |
| Microcontroller | U1 | 1 | Teensy 3.2 | Digi-Key | $22.50 | $22.50 |

**Total Parts Cost: $64.20**

### Power Supply Board (HTS3) Parts List

| Description | Ref | QTY | Part Number | Manufacturer/Supplier | Cost ea. | Total |
|-------------|-----|-----|-------------|----------------------|----------|-------|
| PCB | NA | 1 | HTS3 Rev B | PAD | $45.00 | $45.00 |
| Power Supply | NA | 2 | RS-15-48 | Mean Well/Arrow | $12.40 | $24.80 |
| Power Supply | NA | 1 | IRM-01-3.3 | Mean Well/Arrow | $9.00 | $9.00 |
| Diode | D1,2 | 2 | MUR460G (600V 4A) | - | $0.10 | $0.20 |
| Terminal Strip | TS1 | 1 | TSW-116-23-L-T-LL | Samtec | $2.91 | $2.91 |
| Test Point | NA | 5 | 1249 | Keystone/Mouser | $0.20 | $1.00 |
| Fuse | F1 | 1 | 218.500XP (0.5A 5x20mm Slow Blow) | Littlefuse | $0.75 | $0.75 |
| Fuse Holder | F1 | 1 | 0PTF015BP | Littlefuse | $0.43 | $0.43 |

## Software

### Teensy 3.2 Piezoelectric Control Code

The system includes dedicated control software for driving piezoelectric dispensers with precise waveform generation and synchronized LED strobing for droplet visualization.

**Key Features:**
- **Variable Voltage Control**: Adjustable output voltage for different piezo requirements
- **Configurable Pulse Width**: Microsecond-precise pulse timing control  
- **Frequency Control**: Adjustable droplet generation frequency
- **Drop Counting**: Precise control over number of droplets dispensed
- **Synchronized Strobing**: LED flash synchronization for high-speed droplet imaging
- **Serial Communication**: Real-time parameter adjustment via serial interface

**Control Commands:**
- `V[value]` - Set output voltage (0-4095, 12-bit DAC)
- `P[value]` - Set pulse width in microseconds
- `F[value]` - Set frequency (delay between pulses)
- `D[value]` - Set number of drops to dispense
- `L[value]` - Set LED delay timing for strobing
- `T[value]` - Set LED flash duration
- `W` - Execute square wave dispensing sequence
- `C` - Execute continuous strobing mode
- `S` - Report current parameter settings
- `Z` - Test communication

**Hardware Connections:**
- **DAC Output**: Pin A14 (piezoelectric amplifier input)
- **Amplifier LED**: Pin 3 (indicates amplifier active)
- **Power LED**: Pin 2 (system status)
- **Strobe LED**: Pin 20 (synchronized flash for imaging)
- **Serial**: Software serial on pins 0 (RX) and 1 (TX)

### Complete Teensy 3.2 Source Code

```cpp
// Simple DAC sine wave test on Teensy 3.1
/*
float phase = 0.0;
float twopi = 3.14159 * 2;
int elapsedMicros sec = 0;
*/

#include <SoftwareSerial.h>
#define rxPin 0
#define txPin 1

byte inByte = 0;
SoftwareSerial mySerial(rxPin,txPin); // RX, TX, plug your controlline into pin 8 and connect it to the RX pin on the JRK21v3

int volt = 50;
int freq = 100;
int drops = 100;
int pulse = 50;
int leddelay = 250;
int ledtime = 5;
int onLed = 2;
int ampLed = 3;
int strobLed = 20;

void setup() {
  pinMode(rxPin, INPUT);
  pinMode(txPin, OUTPUT);
  pinMode(onLed, OUTPUT);
  pinMode(ampLed, OUTPUT);
  digitalWrite(onLed, HIGH);
  Serial.begin(9600);
  mySerial.begin(9600);
  Serial.flush();// Give reader a chance to see the output.
  mySerial.flush();// Give reader a chance to see the output.
  analogWriteResolution(12);
}

void loop() {
 if (mySerial.available() >0) {
   inByte = mySerial.read();
   delay(10);
   if ((inByte == 'V')){
    volt = mySerial.readString().toInt();
   }
   else if ((inByte == 'Z')){
    mySerial.print("got it");
    Serial.println("Z was received");
   }
   else if ((inByte == 'S')){
    mySerial.print("Volt: "+String(volt)+" Pulse: " + String(pulse) +" Freq: "+ String(freq) + " Drops: "+String(drops) + " Leddelay:"+String(leddelay) + " Ledtime: "+String(ledtime));
   }
   else if ((inByte == 'F')){
    freq = mySerial.readString().toInt();
   }
   else if ((inByte == 'D')){
    drops = mySerial.readString().toInt();
   }
   else if ((inByte == 'P')){
    pulse = mySerial.readString().toInt();
   }
   else if ((inByte == 'L')){
    leddelay = mySerial.readString().toInt();
   }
   else if ((inByte == 'T')){
    ledtime = mySerial.readString().toInt();
   }
   else if ((inByte == 'W')){
    drivesquarewave(volt, pulse,freq,drops);
   }
   else if ((inByte == 'C')){
    stroboscope(volt, pulse,freq,drops,leddelay,ledtime);
   }
 }
}

/*
String readclientstring(){
  String stepstr;
  int stepcount;
  if(mySerial.available()>0){
      stepstr = mySerial.readString();
      stepcount = stepstr.toInt();
  }
  return stepcount;
}
*/

void drivesquarewave(int volt,int pulse,int freq,int drops){
   digitalWrite(ampLed, HIGH);
   analogWrite(A14, 0);
   int i;
   for (i = 0; i < drops; i++){
   analogWrite(A14, volt);
   delayMicroseconds(pulse);
   analogWrite(A14, 0);
   delayMicroseconds(freq*100);
   }
  digitalWrite(ampLed, LOW);
}

void stroboscope(int volt,int pulse,int freq,int drops,int leddelay,int ledtime){
   int strobtimer = 1;
   int counter = 0;
   digitalWrite(ampLed, HIGH);
   analogWrite(A14, 0);
   int i;
   //for (i = 0; i < drops; i++){
   while (strobtimer > 0 && mySerial.available() == 0){
   analogWrite(A14, volt);
   delayMicroseconds(pulse);
   analogWrite(A14, 0);
   delayMicroseconds(leddelay);
   analogWrite(strobLed,4095);
   delayMicroseconds(100);
   analogWrite(strobLed,0);
   delayMicroseconds(freq*100);
   /*
   total= total - readings[index];
   readings[index] = analogRead(inputPin);
   total= total + readings[index];
   index = index + 1;
   if (index >= numReadings)
     index = 0;
   average = total / numReadings;
   if (average > 500)break;
   */
   strobtimer++;
   }
   //}
   digitalWrite(ampLed, LOW);
}
```

## Applications
- **Microfluidics Research**: Precise droplet dispensing for lab-on-a-chip systems
- **3D Printing**: High-resolution material deposition
- **Droplet Visualization**: Real-time imaging and analysis of droplet dynamics using synchronized stroboscopic photography
- **GeSiM Nano-Plotter Integration**: Compatible mounting for commercial piezoelectric dispensers
- **Custom Experiments**: Flexible waveform control for tailored dispensing solutions
- **High-Speed Imaging**: Synchronized LED strobing for capturing droplet formation and flight dynamics

## Getting Started
1. **Assemble the Hardware**: Follow the provided BOMs and schematics to build the amplifier and power supply boards
2. **3D Print Components**: Print the stroboscope housing and nozzle mounting parts using the provided STL files
3. **Program the Microcontroller**: Upload the provided Teensy 3.2 piezoelectric control code using Arduino or Teensy IDE
4. **Connect Piezoelectric Nozzle**: Mount your piezoelectric dispenser (e.g., GeSiM Nano-Plotter tip) using the appropriate 3D printed mount
5. **Setup Visualization**: Assemble the Arducam housing and stroboscope components for droplet imaging
6. **Calibrate Parameters**: Use serial commands to adjust voltage, pulse width, and frequency for optimal droplet formation
7. **Synchronize Strobing**: Test the synchronized LED flash with droplet generation using the 'C' command
8. **Optimize Settings**: Fine-tune LED delay and timing parameters for clear droplet visualization

## Resources
- **Product Page**: [HTS Resources Piezoelectric Amplifier](https://www.htsresources.com/piezoelectric_amplifier_controller.php)
- **Documentation**: Detailed design specs and BOMs at [HTS Resources](https://www.htsresources.com/dokuwiki/bdev:teensyamplifier)
- **Code Examples**: Complete Teensy 3.2 source code included in repository
- **Community**: Join the discussion on [X](https://x.com) for support and collaboration

## License
This project is licensed under the MIT License. See the `LICENSE` file for details.
