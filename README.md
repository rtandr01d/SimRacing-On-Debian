# Sim Racing On Debian

Below are the basic steps I took to get my Simagic gear and various titles working on Debian 13.

### System I Tested On
```
Linux Information:
Debian 13
KDE Plasma 6.3.6
7.3.8+deb13-amd64

Hardware:
AMD Ryzen 7 9700X
64GB DDR5
Nvidia RTX 5080
```

## Software and Drivers

There is a handy piece of software called SimRig that will help you set up Fanatec, Moza and Simagic hardware. It can install drivers, set the parameters for your gear, and even let you set up generic USB devices as inputs.

https://github.com/Adiakys/SimRig

### Driver issues

The driver for Simagic is available here:

https://github.com/JacKeTUs/simagic-ff

* There are a few bugs in the driver right now. One causes a consistent crash for me with a null pointer dereference. If you feel adventurous enough, edit hid-simagic.c and update this function:

```

static int simagic_input_configured(struct hid_device *hdev,
                                    struct hid_input *hidinput)
{
    struct input_dev *input = hidinput->input;

    /*
     * Some Simagic HID interfaces do not expose an X axis.
     * Do not dereference absinfo unless it exists and ABS_X
     * is actually supported.
     */
    if (!input || !input->absinfo ||
        !test_bit(ABS_X, input->absbit)) {
        hid_dbg(hdev, "No ABS_X axis, skipping axis configuration\n");
        return 0;
    }

    input_set_abs_params(input, ABS_X,
                         input->absinfo[ABS_X].minimum,
                         input->absinfo[ABS_X].maximum, 0, 0);

    return 0;
}
```

* You can follow the instructions to install it with dkms, or allow SimRig to install the driver. However, your mileage may vary, as allowing SimRig to install the driver or using DKMS (as suggested in the github page) makes my Debian install crash and unable to boot. Compiling the module and using insmod on hid-simagic-ff.ko after boot is my only current solution.

The driver for Fanatec is available here:

https://github.com/gotzl/hid-fanatecff

Moza drivers seem to have been merged into the mainline Linux kernel with uiniversal-pidff. You love to see it!

### Gear Setup

Setting up everything in the software is straight forward. Select "Add device", and if your devices are recognized by the driver you should see them available for setup. If you do not, use the "Generic USB device" option.

If I set up all my gear (Alpha EVO wheel base, EVO rim, P-1000 pedals and DS-8X Shifter) individually through the software, I get a nice layout:

<img width="1445" height="934" alt="Screenshot_20261227_113110" src="https://github.com/user-attachments/assets/3eb6ed9e-e13a-4418-9257-acb982506bb5" />


When setting up my pedals, SimRig was unable to see any input when connected directly to the PC. But if I connect the pedals to the back of the base, I can map the pedals by clicking on my wheel base, scrolling to the bottom on clicking "Map pedals".

* As of writing, pedal adjustment is not available for Simagic as that would need to be built into the driver. You can set the pedals up and set the 100% brake pressure for now.

Using the Simagic DS-8X shifter connected via USB directly to the PC has a drawback as well, as you can only map either H-pattern or Sequential. The work around is to connect the shifter to the wheel base's USB ports, and map both the h-pattern and sequential as steering wheel buttons.

This will hide your shifter behind the wheel and you do not get a nice shifter image, but at least you can change between H-pattern and sequential.

## Games

I have tested the below on AC Evo, AC Rally and Le Mans Ultimate. iRacing does not allow Linux due to anti-cheat.

### Proton

You may need to do some experimenting here, but in general the latest GE Proton version should get any game up and running.

You can get GE Proton from the github below, and follow their generic instructions under "Native".

https://github.com/gloriouseggroll/proton-ge-custom

There used to be an LMU branch that fixed some UI issues, however these have been merged into the mainline GE Proton release.

### Scaling For Triple Screens

If you use triple screens like me, you will be wondering how to get triple screen resolutions without Nvidia surround or Eyefinity. Luckily, KDE has a built-in answer for this.

* Open System Settings then scroll to Window Management. Select window Rules then Add New.

* Next, start your game of choice. Once it has opened on a single screen, select "Detect Window Properties" and click on your game.

* This should bring up a sub-window with several different options to choose from. For now, click "Window Class" that says "steam_app_12345 steam_app_12345".

* Next hit "Add Property" and select "Window Title". This should be auto-filled with the window title of the game you started. Be sure both Window class and Window Title are set to "Exact match".

* Do "Add Property" three more times, adding Position, Size and "No title bar and frame".

* Change all three of these new properties to "Force", keep Position at 0x0, then add your desired resolution in Size. 

* Finally make sure the bottom right says "Instantly". If this is causing your game to crash on startup, add a delay.

#### LMU Triple Screens

You should be able to follow the same generic triple screen setup in LMU as you would in Windows, taking into account you can find your settings json file if you follow a video to set it up manually. Here is a good video for that:

https://www.youtube.com/watch?v=YX2ILQxrPr8

For reference, here is my Config_DX11.ini:

<img width="1106" height="538" alt="Screenshot_20261227_120112" src="https://github.com/user-attachments/assets/df5ccd53-4527-4d06-a5fb-7adbaf9f5cd6" />

There is also a dynamic triple screen editor in the game. Start driving and hit Ctrl+Shift+=

You may wish to still use the KDE window rule to get your LMU on the correct monitor and scaling.

### Example Scaling Rules

Here is what my Assetto Corsa Rally rules look like:

<img width="710" height="642" alt="Screenshot_20261227_114852" src="https://github.com/user-attachments/assets/4775ee68-f3fe-4891-ade0-22b88f0891c7" />


With any luck, this should be all you need to get your Sim Racing journey started on Debian. Be sure to use the latest graphics and hardware drivers where possible.
