![](https://github.com/FPGAwars/iceMux/raw/main/wiki/Logo/iceMux-collection-github.png)  

# Contents

* [Introduction](#introduction)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Downloads](#quick-download) 
* [Multiplexers](#multiplexers)  
  * [Mux 2-1](#mux-2-1)
    * [Standard Mux-2-1](#standard-mux-2-1)  
      * [Example 1: Mux2-1 with buttons and LEDs](#example-1-mux-2-1-with-buttons-and-leds)  
      * [Implementation](#implementation)  
    * [Mux-2-1-Bus](#mux-2-1-bus)  
      * [Implementation](#implementation-1)  
    * [N-bits channel Mux-2-1](#n-bits-channel-mux-2-1)  
      * [Implementation](#implementation-2)  
      * [Example 2: 4-bits Mux-2-1 with buttons and LEDs](#example-2-4-bits-mux-2-1-with-buttons-and-leds)  
  * [Mux 4-1](#mux-4-1)  
    * [Standard Mux 4-1](#standard-mux-4-1)
      * [Example 3: 4-bits Mux-4-1 with buttons and LEDs](#example-3-mux-4-1-with-buttons-and-leds)  
      * [Implementation](#implementation-3)  
    * [Mux 4-1-Bus](#mux-4-1-bus)  
    * [N-bits channel Mux-4-1](#n-bits-channel-mux-4-1)  
      * [Example 4: 4-bits Mux-4-1 with buttons and LEDs](#example-4-4-bits-mux-4-1-with-buttons-and-leds)  
      * [Implementation](#implementation-4)  
  * [Mux 8-1](#mux-8-1)
    * [Standard Mux-8-1](#standard-mux-8-1)  
      * [Implementation](#implementation-5)  
      * [Example 5: Mux-8-1 with buttons and LEDs](#example-5-mux-8-1-with-buttons-and-leds)  
    * [Mux 8-1-Bus](#mux-8-1-bus)  
    * [N-bits channel Mux 8-1](#n-bits-channel-mux-8-1)  
      * [Example 6: 4-bits Mux-8-1 with buttons and LEDs](#example-6-4-bits-mux-8-1-with-buttons-and-leds)  
* [Demultiplexers](#demultiplexers)  
  * [Demux 1-2](#demux-1-2)  
    * [Standard Demux-1-2](#standard-demux-1-2)  
      * [Example 7: Demux-1-2 with buttons and LEDs](#example-7-demux-1-2-with-buttons-and-leds)  
      * [Implementation](#implementation-6)  
    * [Demux 1-2 Bus](#demux-1-2-bus)  
      * [Implementation](#implementation-7)  
    * [N-bits channel Demux-1-2](#n-bits-channel-demux-1-2)  
      * [Implementation](#implementation-8)  
      * [Example 8: 4-bits Demux-1-2 with buttons and LEDs](#example-8-4-bits-demux-1-2-with-buttons-and-leds)  
  * [Demux 1-4](#demux-1-4)  
    * [Standard Demux-1-4](#standard-demux-1-4)  
      * [Example 9: Demux-1-4 with buttons and LEDs](#example-9-demux-1-4-with-buttons-and-leds)  
      * [Implementation](#implementation-9)  
    * [Demux 1-4 Bus](#demux-1-4-bus)  
      * [Implementation](#implementation-10)  
    * [N bits channel Demux-1-4](#n-bits-channel-demux-1-4)  
      * [Implementation](#implementation-11)  
      * [Example 10: 2-bits Demux-1-4 with buttons and LEDs](#example-10-2-bits-demux-1-4-with-buttons-and-leds)  
  * [Demux-1-8](#demux-1-8)  
    * [Standard Demux-1-8](#standard-demux-1-8)  
      * [Example 11: Demux-1-8 with buttons and LEDs](#example-11-demux-1-8-with-buttons-and-leds)  
      * [Implementation](#implementation-12)  
    * [Demux-1-8 Bus](#demux-1-8-bus)  
      * [Implementation](#implementation-13)  
    * [N-bits channel Demux-18](#n-bits-channel-demux-1-8)  
      * [Example 12: 2-bits Demux 1-8 with buttons and LEDs](#example-12-2-bits-demux-1-8-with-buttons-and-leds)  
      * [Implementation](#implementation-14)  
* [Translations](#translations)  
* [Organization of the collection](#organization-of-the-collection)  
* [Contributing to the collection](#contributing-to-the-collection)  
  * [Important](#important)  


# Introduction

In this collection you will find **Multiplexers and Demultiplexers**. Use these blocks in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/). All the components of this collection are **combinational**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/intro-01.png)

# Installation in Icestudio  

Find **information about collections** and **how to install** them on this link: [Installing the iceK collection in Icestudio](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio). It was written for the iceK collection as an example. Use the repo of the icegates collection instead

### Quick Download:
* Download the **ZIP file** from the [latest release](https://github.com/FPGAwars/iceMux/releases)
* ...or get the ZIP file with the **latest changes** from the main branch: [iceMux.zip](https://github.com/FPGAwars/iceMux/archive/refs/heads/main.zip)

# Multiplexers

The main multiplexers are **2-to-1**, **4-to-1** and **8-to-1**. There are different flavours for all of them: Standard, Bus input and N-bits channel

## Mux-2-1

All the multiplexers are built from the basic **2-to-1 Mux**, which in turn is built from **logic gates**. There are different flavours

### Standard Mux-2-1

The **basic 2-to-1 multiplexer** have two channels of 1-bit and 1-bit **sel input**. There is a 1-bit output. Its value depends on the **sel** input: When it is 0, the **channel 0** (input 0) is selected and sent to the output. When it is 1, the channel 1 (input 1) is **output**

In this picture two similar **2-1 muxes** are shown, with **flipped inputs**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-01.png)  

#### Example 1: Mux-2-1 with buttons and LEDs

This example is available on the `File/Examples/01-Mux-2-1/Alhambra-II/01-Mux-2-1-button-LED menu`. It is an example of manually testing a **2-to-1 Mux** with a **button** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The LED is ON at its maximum bright when the button is not pressed. When the button is pressed the Led lights at half power

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-02.png)

#### Implementation

The **2-to-1 Mux** is implemented from **logic gates**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-03.png)

The 2-to-1 flipped mux is implemented using the standard 2-to-1 Mux, but with the inputs 1 and 0 interchanged

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-04.png)

The **Mux-2-1-verilog** is exactly the same than the **Mux-2-1**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-05.png)

This is the **verilog code**:

```verilog
assign o = sel ? i1 : i0;
```

### Mux-2-1 Bus

The **Mux-2-1-bus** component is exactly the same as the Mux-2-1, but both inputs, i0 and i1 are taken from the **input bus** instead of from isolated wires

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-06.png)

#### Implementation

The **Mux-2-1-Bus** is implemented with an split block connected to a Mux-2-1

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-07.png)

### N-bits channel Mux-2-1

The **input channels** of multiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 2-to-1 muxes of different channel sizes are shown (2, 3, 4 and 8 bits):

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-08.png)

#### Implementation

The **2-to-1 Muxes of N bits** can be built from 2-1 Muxes of 1 bits connected in paralell. In this figure it is shown the **implementation of the 2-bits Mux-2-1**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-09.png)


#### Example 2: 4-bits Mux-2-1 with buttons and LEDs

This is an example of use of the **4-bits 2-to-1 multiplexer**. Every channel has a 4-bits number: `1010` and `0101`. The button selects which number is displayed on the LEDs

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-2-1-10.png)

## Mux 4-1

The **4-to-1** multiplexer is built from **2-to-1** Multiplexers, which in turn are built from **logic gates**. There are different flavours

### Standard Mux-4-1

The **4-to-1 multiplexer** have four channels of 1-bit and 2-bits **sel input**. There is a 1-bit output. Its value depends on the **sel** input. When sel is equal to *n*, where n is a 2-bit number (0-3), the channel n is sent to the output

In this picture two similar **4-1 muxes** are shown, with **flipped inputs**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-01.png)

#### Example 3: Mux-4-1 with buttons and LEDs

This example is available on the `File/Examples/03-Mux-4-1/Alhambra-II/03-Mux-4-1-button-LED menu`. It is an example of manually testing a **4-to-1 Mux** with a **button** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. There are four signal with duty cicles of 0%, 25%, 50% and 100%. Initially the channel 0 is selected. By pressing the button the following channels are selected: 1,2,3 and 0 again

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-02.png)

#### Implementation

The **Mux-4-1-Bus** is implemented from three **Mux-2-1**  and  a split block. The first two Mux-2-1 work in paralell and select the two most significant bits (sel=1x) or the two least significant bits (sel=0x). The last Mux-2-1 select between these two bits

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-03.png)

The **Mux-4-1-verilog** is exactly the same than the **Mux-4-1**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-04.png)

This is the **verilog code**:

```verilog
/-- Mux-4-1
assign o = (sel == 2'b00) ? i0 :
           (sel == 2'b01) ? i1 :
           (sel == 2'b10) ? i2 : 
                            i3;

```

### Mux-4-1 Bus

The **Mux-4-1-bus** component is exactly the same as the Mux-4-1, but the four inputs are taken from the **input bus** instead of isolated wires

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-05.png)

### N-bits channel Mux-4-1

The **input channels** of multiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 4-to-1 muxes of different channel sizes are shown (2, 3, 4 and 8 bits):

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-06.png)

#### Example 4: 4-bits Mux-4-1 with buttons and LEDs

This is an example of use of the **4-bits 4-to-1 multiplexer**. Every channel has a 4-bits number: `1010`, `0101`, `0011` and `1100`. The buttons selects which number is displayed on the LEDs: channels from 0 to 3

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-07.png)

#### Implementation

The 4-bits Mux-4-1 is implemented by means of **four 1-bits Mux-4-1 muxes in paralell**, and the necessary **Join** and **Split** blocks

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-4-1-08.png)

## Mux 8-1

The **8-to-1** multiplexer is built from **2-to-1** Multiplexers, which in turn are built from **logic gates**. There are different flavours

### Standard Mux-8-1

The **8-to-1 multiplexer** have eight channels of 1-bit, and 3-bits **sel input**. There is a 1-bit output. Its value depends on the **sel** input. When sel is equal to *n*, where n is a 3-bit number (0-7), the channel *n* is sent to the output

In this picture two similar **8-1 muxes** are shown, with **flipped inputs**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-01.png)

#### Example 5: Mux-8-1 with buttons and LEDs

This example is available on the `File/Examples/05-Mux-8-1/Alhambra-II/05-Mux-8-1-button-LED menu`. It is an example of manually testing a **8-to-1 Mux** with a **button** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. There are four signal with duty cicles of 0%, 1.5%,  3%, 6%, 12%, 25%, 50% and 100%. Initially the channel 0 is selected. By pressing the button the following channels are selected: 0,1,2,3,4,5,6,7 and 0 again

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-02.png)

#### Implementation

The **Mux-8-1-Bus** is implemented from two **Mux-4-1**, one **Mux-2-1** and  a split block. The first two Mux-4-1 work in paralell and select the four odd numbers (block of 4 bits) or the four event numbers. The last Mux-2-1 select between these two bits

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-03.png)

The **Mux-8-1-verilog** is exactly the same than the **Mux-8-1**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-04.png)

This is the **verilog code**:

```verilog
//-- Mux-8-1
assign o = (sel == 3'b000) ? i0 :
           (sel == 3'b001) ? i1 :
           (sel == 3'b010) ? i2 : 
           (sel == 3'b011) ? i3 :
           (sel == 3'b100) ? i4 :
           (sel == 3'b101) ? i5 :
           (sel == 3'b110) ? i6 :
                             i7;

```

### Mux-8-1 Bus

The **Mux-8-1-bus** component is exactly the same as the Mux-8-1, but the eight inputs are taken from the **input bus** instead of isolated wires

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-06.png)

### N-bits channel Mux-8-1

The **input channels** of multiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 8-to-1 muxes of different channel sizes are shown (2, 3, 4 and 8 bits):

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-07.png)

#### Example 6: 4-bits Mux-8-1 with buttons and LEDs

This is an example of use of the **4-bits 8-to-1 multiplexer**. Every channel has a 4-bits number: `0001`, `0010`, `0100`, `1000`, `1001`, `1010`,`1100` and `1100`. The buttons selects which number is displayed on the LEDs: channels from 0 to 7

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/mux-8-1-08.png)

# Demultiplexers

The main demultiplexer are **1-to-2**, **1-to-4** and **1-to-4**. There are different flavours for all of them: Standard, Bus output and N-bits channel

## DeMux-1-2

The main demultiplexers are **1-to-2**, **1-to-4** and **1-to-8**. There are different flavours for all of them: Standard, Bus input and N-bits channel

All the demultiplexers are built from the basic **1-to-2 DeMux**, which in turn is built from **logic gates**

### Standard DeMux-1-2

The **basic 1-to-2 demultiplexer** have two output channels of 1-bit, one 1-bit input channel and one 1-bit **sel input**. The input is output to the channel given by the **sel** input: When it is 0, it is output to the **channel 0**. When it is 1, it is output to the channel 1

In this picture two similar **1-2 demuxes** are shown, with **flipped outputs**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-01.png)  

#### Example 7: DeMux-1-2 with buttons and LEDs

This example is available on the `File/Examples/07-DeMux-1-2/Alhambra-II/07-DeMux-1-2-button-LED menu`. It is an example of manually testing a **1-to-2 DeMux** with a **button** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. When the button is pressed, the LED1 is ON. When it is not pressed, the LED0 is ON

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-02.png)

#### Implementation

The **1-to-2 DeMux** is implemented from **logic gates**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-03.png)

The 1-to-2 flipped mux is implemented using the standard 1-to-2 DeMux, but with the outputs 1 and 0 interchanged

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-04.png)

The **DeMux-1-2-verilog** is exactly the same than the **DeMux-1-2**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-05.png)

This is the **verilog code**:

```verilog
assign {o1,o0} = i << sel;
```

### DeMux-1-2 Bus

The **DeMux-1-2-bus** component is exactly the same as the DeMux-1-2, but both outputs, o0 and o1 are taken from the **output bus** instead of isolated wires

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-06.png)

#### Implementation

The **DeMux-1-2-Bus** is implemented with a DeMux-1-2 connected to a joint block 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-07.png)

### N-bits channel DeMux-1-2

The **input channels** of multiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 2-to-1 muxes of different channel sizes are shown (2, 3, 4 and 8 bits):

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-08.png)

#### Implementation

The **1-to-2 Demuxes of N bits** can be built from 1-2 DeMuxes of 1 bits connected in paralell. In this figure it is shown the **implementation of the 2-bits DeMux-1-2**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-09.png)


#### Example 8: 4-bits DeMux-1-2 with buttons and LEDs

This is an example of use of the **4-bits 1-to-2 demultiplexer**. The 4-bits constant is displayed either on the 4 most significant LEDs or the 4 least significant LED, depending on the button SW1 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-2-10.png)

## DeMux-1-4

All the demultiplexers are built from the basic **1-to-2 DeMux**, which in turn is built from **logic gates**. There are different flavours

### Standard DeMux-1-4

The **1-to-4 demultiplexer** have four output channels of 1-bit, one 1-bit input channel and one 2-bits **sel input**. The input is sent to the output channel given by the **sel** input: 0-3

In this picture two similar **1-4 demuxes** are shown, with **flipped outputs**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-01.png)  

#### Example 9: DeMux-1-4 with buttons and LEDs

This example is available on the `File/Examples/09-DeMux-1-4/Alhambra-II/09-DeMux-1-4-button-LED menu`. It is an example of manually testing a **1-to-4 DeMux** with a **button** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The 1-bit is sent to the LED0, 1, 2 or 3 sequentially. When the button is pressed, the next LED is ON

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-02.png)

#### Implementation

The **1-to-4 DeMux** is implemented from three **1-to-2 Demultiplexers** and a split block

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-03.png)

The **DeMux-1-4-verilog** is exactly the same than the **DeMux-1-4**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-04.png)

This is the **verilog code**:

```verilog
assign {o3, o2, o1, o0} = i << sel;

```

### DeMux-1-4 Bus

The **DeMux-1-4-bus** component is exactly the same as the DeMux-1-4, but all the outputs are grouped into a 4-bits **output bus**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-05.png)

#### Implementation

The **DeMux-1-4-Bus** is implemented with a DeMux-1-4 connected to a joint block 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-06.png)

### N-bits channel DeMux-1-4

The **input channels** of multiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 1-to-4 demuxes of different channel sizes are shown (2, 3, 4 and 8 bits):

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-07.png)

#### Implementation

The **1-to-4 Demuxes of N bits** can be built from 1-2 DeMuxes of 1 bits connected in paralell. In this figure it is shown the **implementation of the 2-bits DeMux-1-4**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-08.png)

#### Example 10: 2-bits DeMux-1-4 with buttons and LEDs

This is an example of use of the **2-bits 1-to-4 demultiplexer**. The 2-bits constant is displayed on four groups of two LEDs. Channel 0 is composed of LEDs 0 and 1, Channel 1: LEDs 2 and 3, Channel 2: LEDs 4 and 5 and Channel 3: LEDs 6 and 7. When the button is pressed, the output channel is increased 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-4-09.png)

## DeMux-1-8

All the 1-to-8 demultiplexers are built from **1-to-4 DeMux**. There are different flavours

### Standard DeMux-1-8

The **1-to-8 demultiplexer** have eight output channels of 1-bit, one 1-bit input channel and one 3-bits **sel input**. The input is sent to the output channel given by the **sel** input: 0-7

In this picture two similar **1-7 demuxes** are shown, with **flipped outputs**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-01.png)  

#### Example 11: DeMux-1-8 with buttons and LEDs

This example is available on the `File/Examples/11-DeMux-1-8/Alhambra-II/11-DeMux-1-8-button-LEDs menu`. It is an example of manually testing a **1-to-8 DeMux** with a **button** and **LEDs**, for the **Alhambra-II** ICE40 FPGA board. The 1-bit is sent to the LED0, 1, 2,... or 7 sequentially. When the button is pressed, the next LED is ON

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-02.png)

#### Implementation

The **1-to-8 DeMux** is implemented from seven **1-to-2 Demultiplexers** and a split block

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-03.png)

The **DeMux-1-8-verilog** is exactly the same than the **DeMux-1-8**, but implemented directly in **verilog**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-04.png)

This is the **verilog code**:

```verilog
assign {o7,o6, o5, o4, o3, o2, o1, o0} = i << sel;

```
### DeMux-1-8 Bus

The **DeMux-1-8-bus** component is exactly the same as the DeMux-1-8, but all the outputs are grouped into a 8-bits **output bus**

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-05.png)

#### Implementation

The **DeMux-1-8-Bus** is implemented with a DeMux-1-8 connected to a joint block 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-06.png)


### N-bits channel DeMux-1-8

The **input channels** of the demultiplexer can have **any size**. These **N-bits channels** are sent to the N-bit output when selected. In this figure 1-to-8 demuxes of different channel sizes are shown (2, 3, 4 and 8 bits):


![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-07.png)

#### Example 12: 2-bits DeMux-1-8 with buttons and LEDs

This is an example of use of the **2-bits 1-to-8 demultiplexer**. The 2-bits constant is displayed on 16 virtual. When the button SW1 is pressed, the output channel is increased. The SW2 button select which group of 8 LEDs display on the LEDs (the 8 most significant or the 8 least significant) 

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-08.png)

#### Implementation

The **1-to-8 Demuxes of N bits** can be built from 1-8 DeMuxes of 1 bits connected in paralell. In this figure it is shown the **implementation of the 2-bits DeMux-1-8**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/demux-1-8-09.png)

# Translations

The collection can be translated to any language. Any translation is very welcome!! 😀️ If you want to **translate** it to your **native languaje** please **follow these instructions**: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language). This instructions are for the **iceK** collection, but the translation procedure is the same for any other collection

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/translation2-01.png)

# Organization of the collection

The **Organization of this collections** is exactly the same than all the other collections. It consist of the following **folders**:

* `blocks`: This is were the **icestudio blocks** are located, with all the elements of the collection, organized by subfolders
* `examples`: Circuit examples ready to use in Icestudio. Inside this examples there are some **special elements**:
  * `00-Index.ice`:  Collection **index**. Here you will see some of the more important blocks that the collection contains
  * `TESTs`: This is used by the **collection developer** for testing the different blocks. Everytime a block is added, it should be tested somehow. That tests are in that folder. This is not likely for the standar user, so you can skip it
* `icons`: Here you will find the **SVG files** for the **icons** used in the collection blocks. You can edit them or create new icons from them  
  * `block+icon`: Some of the **blocks in SVG**, for using them in your **documentations**. These are some examples:
* `locale`: Folder with the English texts and their translation into other languages
* `wiki`: Images used in this wiki


This is the **Index** file:

* **00-Index.ice**:

![](https://github.com/FPGAwars/iceMux/raw/main/wiki/images/index-01.png)

# Contributing to the collection

Contributions are welcome! 😀️

You can contribute in different manners:

* **Adding new blocks**
* **Translating** the collection to your language
* **Migrating** the examples to more boards

These are the **steps to follow** for contributing:

1. Fork the **icemux** repo into your github account
2. Clone it to your computer
3. Install the collection as an external collection, so that you can access it from icestudio (See: [Other uses: External collection](https://github.com/FPGAwars/iceK/wiki#other-uses-external-collections))
4. Create your own block 
5. Save it and click on **Tools/Collection/Reload** for using it and testing it
6. Commit and push to your repo
7. Emit a pull request

## Important!

* **The main language is English**: Create all your blocks and examples in English (the English text should be inside de .ice files). Then translate it to your local language (if you like), following the instructions mentioned here: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language)  

* The **icemux** collection is ONLY FOR MULTIPLEXERS/DEMULTIPLEXERS. If you want to contribute with other type of blocks, do it in its corresponding collection (iceK, iceGates, iceRegs, iceFF....)


-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
