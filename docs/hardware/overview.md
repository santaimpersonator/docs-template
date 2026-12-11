---
title: Hardware Overview
description: Overview of the board design, components, and interfaces
custom_edit_url: https://github.com/sparkfun/insert_github_repo_name/edit/main/docs/hardware/overview.md
sidebar_position: 1
sidebar_custom_props: { iconify: 'material-symbols:developer-board' }
---

## Design Files
The following files are also available in the [**Product Resources**](resources/resources.md) section of the hookup guide:


- [Schematic](pathname:///board_files/schematic.pdf)
- [KiCad Files](pathname:///board_files/kicad_files.zip)
- [STEP File](pathname:///3d_model/cad_model.step)
- [Board Dimensions](pathname:///board_files/dimensions.pdf): 1.70" x 1.70" (43.2mm x 43.2mm)



### Board Dimensions
The basic dimensions of the circuit board are illustrated in the drawing below; the listed measurements are in millimeters.


<figure>
{/* ![Board Dimensions](pathname:///board_files/dimensions.png) */}
<figcaption>Dimensions of the PCB in millimeters.</figcaption>
</figure>


<details onToggle={(event) => {
  if (event.currentTarget.open) {
    event.currentTarget.querySelectorAll('iframe[data-src]').forEach((iframe) => {
      iframe.src = iframe.dataset.src;
      iframe.removeAttribute('data-src');
    });
  }
}}>
<summary>**Need More Dimensions?**</summary>

For more dimensions, users can download the [KiCad files](pathname:///board_files/kicad_files.zip) for this board. These files can be opened in KiCad and additional measurements can be made with the dimensions tool.


:::note[KiCad Software]
KiCad is free, open-source computer-aided design (CAD) program for electronics. Click on the button below to download their software.


<div style={{ display: 'flex', justifyContent: 'center' }}>
[<Link className="button button--secondary button--medium">Download <SvgPrimaryKicad className="logo" style={{ height: '14px' }} /></Link>](https://www.kicad.org/download/)
</div>
:::


:::note[Dimensions Tool]
This video demonstrates how to utilize the dimensions tool in KiCad, to get additional measurements:


<div style={{ display: 'flex', justifyContent: 'center' }}>
<iframe width="500" height="281" data-src="https://www.youtube.com/embed/-eXuD8pkCYw" title="KiCad Dimension Tool" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
:::
</details>



### Board Layout
The major components of the PCB are shown in the model below.

{/* <model-view> Instructions */}
{/* ========================= */}

{/* Link Assets */}
{/* The link to the assets for the <model-view> element must be releative the URL for this page; i.e. `src="./../3d_model/web_model.glb"`*/}

{/* Button Position */}
{/* The data-position="-0.018288m 0.0034m 0.00889m" for the <Button> element represents the distance in the (`x-axis`, `z-axis`, -`y-axis`) from the origin for the 3D model*/}


<model-viewer src="./../3d_model/web_model.glb" poster="./../3d_model/poster.png" camera-controls tone-mapping="neutral" shadow-intensity="1" exposure="1" camera-orbit="0deg 0deg 0.1m" field-of-view="30deg" style={{height: '450px', width: '100%'}}>
	<button class="Hotspot" slot="hotspot-1" data-position="0.00625m 0.002m 0.0015m" data-normal="0m 0m 0m" data-visibility-attribute="visible" onClick={() => {window.location.href='#product-component-name';}}>
        <div class="HotspotAnnotation">Product Component Name</div>
    </button>
	<button class="Hotspot" slot="hotspot-2" data-position="-0.018288m 0.0034m 0.00889m" data-normal="0m 0m 0m" data-visibility-attribute="visible" onClick={() => {window.location.href='#usb-c-connector';}}>
        <div class="HotspotAnnotation">USB-C Connector</div>
    </button>
	<button class="Hotspot" slot="hotspot-6" data-position="-0.0127m 0.0032m -0.0216m" data-normal="0m 0m 0m" data-visibility-attribute="visible" onClick={() => {window.location.href='#qwiic-connectors';}}>
        <div class="HotspotAnnotation">Qwiic Connector</div>
    </button>
	<button class="Hotspot" slot="hotspot-7" data-position="-0.0127m 0.0032m 0.0216m" data-normal="0m 0m 0m" data-visibility-attribute="visible" onClick={() => {window.location.href='#qwiic-connectors';}}>
        <div class="HotspotAnnotation">Qwiic Connector</div>
    </button>
</model-viewer>


<details>
<summary>Manipulate the 3D Model</summary>
| Controls       | Mouse              | Touchscreen    |
| :------------- | :----------------: | :------------: |
| Zoom           | Scroll Wheel       | 2-Finger Pinch |
| Rotate         | Left-Click & Drag  | 1-Finger Drag  |
| Move/Translate | Right-Click & Drag | 2-Finger Drag  |
</details>


- **[Product Component Name](#product-component-name)**
:   The Product Component Name
- **[USB-C Connector](#usb-c-connector)**
:   The primary inteface for powering and interacting with the board
- **[Qwiic Connectors](#qwiic-connectors)**
:   Exposes the I<sup>2</sup>C interface of the Product Component Name
- **Header Pins**
:   Exposes pins to [power the board](#power) and breaks out the [interfaces of the Product Component Name](#peripherals-and-io-pins)


:::tip
A 3D model of this board is available as a `*.step` file, to integrate the PCB into other CAD programs:

<div style={{ display: 'flex', justifyContent: 'center' }}>
[<Link className="button button--secondary button--medium"><Icon icon="octicon:download-16" /> Download the `*.step` File</Link>](pathname:///3d_model/cad_model.step)
</div>
:::



## USB-C Connector
The USB connector is provided to power and interface with the Product Component Name. For most users, it will be the primary method for communicating with the Product Component Name.


<figure>
{/* ![USB-C Connector](/img/hookup_guide/usb_connector.png) */}
<figcaption>The USB-C connector on the SparkFun Product Name.</figcaption>
</figure>



### CH342 Converter
The [CH342 USB-to-serial converter](pathname:///component_documentation/CH342_Datasheet.pdf) allows users to interface with the `UART0` port of the Product Component Name through the USB-C connector. To utilize the CH342, users may need to install a USB driver, which can be downloaded from the [manufacturer website](https://www.wch-ic.com/search?q=CH342&t=downloads).


- Once the USB driver is installed, two virtual `COM` ports will be emulated. These can be used as standard `COM` ports to access the Product Component Name.
	- `Channel A`: `UART0` of the Product Component Name
	- `Channel B`: N/A


<figure>
{/* ![CH342](/img/hookup_guide/uart0.png) */}
<figcaption>The interface connections of the CH342 USB-to-serial converter.</figcaption>
</figure>


::::tip[USB Drivers]
Users can download the latest USB drivers from the WCH website, by clicking the buttons below:


- <Icon icon="mdi:microsoft-windows" width="24" height="24" /> **Windows:** [<Link className="button button--medium button--secondary"><Icon icon="octicon:download-16" width="16" height="16" /> Download Page for `CH343SER.EXE`</Link>](https://www.wch-ic.com/downloads/CH343SER_EXE.html)
- <Icon icon="mdi:apple" width="24" height="24" /> **macOS:** [<Link className="button button--medium button--secondary"><Icon icon="octicon:download-16" width="16" height="16" /> Download Page for `CH341SER_MAC.ZIP`</Link>](https://www.wch-ic.com/downloads/CH34XSER_MAC_ZIP.html)
- <Icon icon="mdi:linux" width="24" height="24" /> **Linux:** A USB driver is not required for most Linux-based operating systems


{/* Old Method */}
{/* <Link className="button button--medium button--secondary" link="https://www.wch-ic.com/downloads/CH34XSER_MAC_ZIP.html"><Icon icon="octicon:download-16" width="16" height="16" /> Download Page for `CH341SER_MAC.ZIP`</Link> */}
::::



## Power
The SparkFun Product Name only requires **3.3V** to power all of the board's components. The simplest method to power the board is through the USB-C connector. Alternatively, the board can also be powered through the other connectors and [PTH](https://en.wikipedia.org/wiki/Through-hole_technology) pins.


<figure>
{/* ![Power connections](/img/hookup_guide/power_connections.png) */}
<figcaption>SparkFun Product Name's power connections.</figcaption>
</figure>


Below is a general summary of the power circuitry on the board, broken out as [PTH](https://en.wikipedia.org/wiki/Through-hole_technology) pins:


- **`VCC`** - The voltage from the USB-C connector, usually **5V**
	- Input Voltage Range: 4.4 - 5.5 V
	- Power source for the entire board
		- Powers the 3.3V voltage regulator (RT9080), which can source up to 600mA
- **`3V3`** - Provides a regulated 3.3V from the [RT9080](pathname:///component_documentation/RT9080.pdf), using the power supplied from the `5V` pin or USB-C connector
	- Used to power the Product Component Name, the LEDs, backup battery, and the power pin of...
	- Controlled by the `3V3_EN` pin, which is enabled by default
- **`3V3_EN`** - Enables the voltage output from the [RT9080](pathname:///component_documentation/RT9080.pdf), 3.3V voltage regulator
	- Enabled by default *(active `HIGH`)*
- **`RST`** - Used to reset the Product Component Name
	- Driving the pin `LOW` triggers a restart of the Product Component Name
- **`GND`** - The common ground or the 0V reference for the voltage supplies


:::info[Input Voltage]
While the [RT9080](pathname:///component_documentation/RT9080.pdf) LDO regulator has an input voltage range of 1.2 - 5.5V, a minimum supply voltage of **3.5V** is recommended for a 3.3V output.
:::


:::info
For more information, users can reference the [schematic](pathname:///board_files/schematic.pdf) and the datasheets of the individual components on the board.
:::


## Product Component Name
The [Product Component Name](pathname:///component_documentation/datasheet.pdf) from [Manufacturer Name](manufacturer-url) is a...


<figure>
{/* ![Product Component Name](/img/hookup_guide/main_component.png) */}
<figcaption>The Product Component Name on the SparkFun Product Name.</figcaption>
</figure>


**Features:**

<div className='container'>
<div className='row padding-bottom--md'>

<div className='col col--6'>


- Operating Limits:
	- Voltage: **2.8 - 4.3V**
	- Temperature: -40 - 85&deg;C
- Power Consumption: &lt;400 mW *(typically 100 mA @ 3.3V)*
- I/O Voltage: 2.8V


</div>


<div className='col col--6'>


- Interfaces
	- 3x UART Ports
		- Baud Rate: 115200bps *(default)*
	- 1x I<sup>2</sup>C
	- 1x SPI
	- 2x Digital I/O


</div>

</div>
</div>


:::info
For more information, please refer to the [Product Component Name datasheet](pathname:///component_documentation/datasheet.pdf).
:::



## Peripherals and I/O Pins
The I/O pins and interfaces of the Product Component Name are broken out to...


<figure>
{/* ![I/O pins](/img/hookup_guide/gpio.png) */}
<figcaption>The I/O pins for the SparkFun Product Name.</figcaption>
</figure>



## Qwiic Connectors
There are two Qwiic connectors, which are connected to the I<sup>2</sup>C interface of the...


<figure>
{/* ![Qwiic connector](/img/hookup_guide/qwiic.png) */}
<figcaption>The Qwiic connector on the SparkFun Product Name.</figcaption>
</figure>



{/* Admonition - Option 1 */}
{/* ===================== */}

:::info
The [Qwiic connect system](https://www.sparkfun.com/qwiic) is a solderless, polarized connection system that allows users to seamlessly daisy chain I<sup>2</sup>C boards together. Play the video to learn more about the Qwiic connect system.

<div style={{ display: 'flex', justifyContent: 'center' }}>
<iframe width="500" height="281" src="https://www.youtube.com/embed/x0RDEHqFIF8" title="SparkFun's Qwiic Connect System" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
:::



{/* Admonition - Option 2 */}
{/* ===================== */}

<details onToggle={(event) => {
  if (event.currentTarget.open) {
    event.currentTarget.querySelectorAll('iframe[data-src]').forEach((iframe) => {
      iframe.src = iframe.dataset.src;
      iframe.removeAttribute('data-src');
    });
  }
}}>
<summary>**What is Qwiic?**</summary>

{/* Qwiic Banner */}
<figure>
[![Qwiic Logo - light theme](/img/qwiic/qwiic_logo-light.png#light-mode)](https://www.sparkfun.com/qwiic)
[![Qwiic Logo - dark theme](/img/qwiic/qwiic_logo-dark.png#dark-mode)](https://www.sparkfun.com/qwiic)
</figure>


---


The [Qwiic connect system](https://www.sparkfun.com/qwiic) is a solderless, polarized connection system that allows users to seamlessly daisy chain I<sup>2</sup>C boards together. Play the video, to learn more about the Qwiic connect system or click on the banner above to learn more about [Qwiic products](https://www.sparkfun.com/qwiic).


<div style={{ display: 'flex', justifyContent: 'center' }}>
<iframe width="500" height="281" data-src="https://www.youtube.com/embed/x0RDEHqFIF8" title="SparkFun's Qwiic Connect System" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
<br />


:::note[Features of the Qwiic System]

<div className="qwiic-features">
![no soldering - light theme](/img/qwiic/no_soldering-light.png#light-mode)
![no soldering - dark theme](/img/qwiic/no_soldering-dark.png#dark-mode)

<p>*No Soldering*<br />
Qwiic cables (4-pin JST) plug easily from development boards to sensors, shields, accessory boards and more, making easy work of setting up a new prototype.</p>
</div>


<div className="qwiic-features">
![polarized connector - light theme](/img/qwiic/polarized_connector-light.png#light-mode)
![polarized connector - dark theme](/img/qwiic/polarized_connector-dark.png#dark-mode)

<p>*Polarized Connector*<br />
There's no need to worry about accidentally swapping the `SDA` and `SCL` wires on your breadboard. The Qwiic connector is polarized so you know you’ll have it wired correctly every time.</p>
</div>


<div className="qwiic-features">
![daisy chainable - light theme](/img/qwiic/daisy_chainable-light.png#light-mode)
![daisy chainable - dark theme](/img/qwiic/daisy_chainable-dark.png#dark-mode)

<p>*Daisy Chain-able*<br />
It’s time to leverage the power of the I<sup>2</sup>C bus! Most Qwiic boards will have two or more connectors on them, allowing multiple devices to be connected.</p>
</div>
:::
</details>


:::note
The part numbers for the PCB connector is `SM04B-SRSS` ([Datasheet](https://cdn.sparkfun.com/assets/parts/1/2/2/8/9/Qwiic_Connector_Datasheet.pdf)) and the mating connector on the cables is `SHR04V-S-B`; or an equivalent *1mm pitch, 4-pin JST connection*.
:::



## Status LEDs
There are four status LEDs on the SparkFun Product Name:


<figure>
{/* ![Status LEDs](/img/hookup_guide/LEDs.png) */}
<figcaption>The status LED indicators on the SparkFun Product Name.</figcaption>
</figure>


- `PWR` - Power *(Red)*
	- Turns on once 3.3V power is supplied to the board
- `LED` - LED *(Blue)*
	- Add description...


:::tip[Jumpers]
There are jumpers attached to some of the LEDs. For low power applications, these jumpers can be cut to disable their respective LED. *See the **[Jumpers](#jumpers)** section for more details.*
:::



## Jumpers


:::note[Never modified a jumper before?]
Check out our [Jumper Pads and PCB Traces tutorial](https://learn.sparkfun.com/tutorials/664) for a quick introduction!
:::


There are five jumpers on these board that can be used to easily modify the hardware connections.


<figure>
{/* ![Jumpers](/img/hookup_guide/jumpers.png) */}
<figcaption>The jumpers on the bottom of the SparkFun Product Name.</figcaption>
</figure>


- **`SHLD`** - This jumper can be cut to disconnect the shield of the USB-C connector from the board's ground plane.
- **`PWR`** - This jumper can be cut to remove power from the red, power LED.
- **`MEAS`** - This jumper can be cut to to measure the current coming into the board from the `VCC` pin.
