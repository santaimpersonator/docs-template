---
title: Software Overview
description: A guide on recommended software
custom_edit_url: https://github.com/sparkfun/insert_github_repo_name/edit/main/docs/software/overview.md
sidebar_position: 1
sidebar_custom_props: { iconify: 'fa7-solid:computer' }
---

## CH342 USB Driver
The latest USB drivers for the CH342 USB-to-Serial converter can be downloaded from the [manufacturer's website](https://www.wch-ic.com/search?q=CH342&t=downloads).


:::note[Archived Files]
If you can't reach the WCH website, an **archived version** of the USB drivers can be downloaded using the buttons below:

- <Icon icon="mdi:microsoft-windows" width="24" height="24" /> **Windows:** [<Link className="button button--medium button--secondary"><Icon icon="octicon:download-16" width="16" height="16" /> Download the `CH343SER.EXE`</Link>](pathname:///usb_driver/CH343SER.EXE)
- <Icon icon="mdi:apple" width="24" height="24" /> **macOS:** [<Link className="button button--medium button--secondary"><Icon icon="octicon:download-16" width="16" height="16" /> Download the `CH341SER_MAC.ZIP`</Link>](pathname:///usb_driver/CH341SER_MAC.ZIP)
- <Icon icon="mdi:linux" width="24" height="24" /> **Linux:** A USB driver is not required for most Linux-based operating systems
:::



Once the USB driver is installed, two virtual `COM` ports will be emulated. They can be used as standard `COM` ports. Use the `Channel A` port to access the `UART0` interface of the Product Component Name.


- `Channel A`: `UART0` of the Product Component Name
- `Channel B`: None


:::info[Default Settings]
The UART ports of the Product Component Name have the following default configuration:


- Baud Rate: 115200bps
- Data Bits: 8
- Parity: No
- Stop Bits: 1
:::



## Arduino IDE
Most users may already be familiar with the Arduino IDE and its use. However, for those of you who have never heard the name *Arduino* before, feel free to check out the [Arduino website](https://www.arduino.cc/en/Guide/HomePage). To get started with using the Arduino IDE, check out our tutorials below:


- [What is an Arduino?](https://learn.sparkfun.com/tutorials/50)
- [Installing the Arduino IDE](https://learn.sparkfun.com/tutorials/61)
- [Installing an Arduino Library](https://learn.sparkfun.com/tutorials/15)
- [Installing Board Definitions in the Arduino IDE](https://learn.sparkfun.com/tutorials/1265)



### Arduino Library Name
The [Arduino Library Name](arduino_library-url) can be installed from the library manager in the Arduino IDE by searching for:

```txt
Arduino Library Name
```

<figure>
{/* ![Library listed in the library manager of the Arduino IDE](/img/hookup_guide/arduino_library.png) */}
<figcaption>Arduino Library Name in the library manager of the Arduino IDE.</figcaption>
</figure>



:::info[Manually Download the Arduino Library]
For users who would like to manually download and install the library, the `*.zip` file can be accessed from the [GitHub repository](arduino_library-url) or downloaded by clicking the button below.


<p className="text--center">
<Link className="button button--medium button--primary" link="arduino_library-url/archive/refs/heads/main.zip"><Icon icon="octicon:download-16" width="16" height="16" /> Download the Arduino Library</Link>
</p>

:::
