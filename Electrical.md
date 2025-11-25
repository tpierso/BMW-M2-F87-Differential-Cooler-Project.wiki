> [!WARNING]
> I am quite a notice with vehicle wiring, but this was something I conceptualized. The harness is still yet to be built out, so more will be coming. Always verify with other source knowledgeable on the subject or pay a professional if you're uncomfortable. Also, its always best to err on the side of caution with wire gauge sizing--fires happen and that's likely going to be where it starts. 
 
### Concepts
> A general wiring diagram can be found [here](https://github.com/tpierso/BMW-M2-F87-Differential-Cooler-Project/blob/main/Diff_cooler_wiring_diagram%20(bussed%20variation).drawio.pdf).

**Summary**

180F Setrab Thermal switch act as our "trigger" to power on the oil pump and the fan. The reason behind this is Mocal and BMW (in the M2 CS Racing technical documentation) specify that circulating 75W140 gear oil while cold can put significant strain on the EOP2 oil pump. 

**Fuses and Relays**
The BMW F-Series rear power distribution box has empty fuses that are already fused, but don't have any devices connected to them. Terminal 15 requires ignition for it to power on the device; however, it is meant for lower powered devices. Terminal 30 (30, 30B, and 30F) are all used for higher power devices--ECUs, fuel pumps, ect. 

As such, I decided to leverage a bussed version of the Eaton Bussman boxes. A 30A fuse in the stock fuse box would route power to Eaton 12V Power bus. Naturally. The other bus would provide the signal from the thermal switch. 

In the Eaton Bussman, I would be running a 15A fuse for the fan and a 7.5A fuse for the oil pump. Power from the fuse would just need a jumper to the relay terminal 30 (not to be confused with BMW's OE power labeling). Both 12V to the devices and ground for the relays would route out of the box--the ground to the OEM ground blade plate in the trunk and to the 12V out to the respective devices. 

The thermal switch (discussed below) would have its power wire route to the factory fuse box on a 5A fuse in terminal 15 (KL15) --essentially this would only power the thermal switch with ignition on. This way--despite the Eaton being on uninterrupted power from terminal 30--would only energize the relays when the ignition is on as the thermal switch requires 12V power to provide signal to terminal 86 on the relays (meaning only when set temp is hit on the switch and the circuit is hit. 

**Relays**
While the electrical system on BMW F-Series cars have relays already in the mix, KL15 is typically used for lower voltage devices. The relays in the Eaton are added to ensure we can keep strain off the factory electrical devices and fuse box, but still have intelligent triggering around the added devices.

  * Terminal 86 is bussed to the terminal 86 buss on the Eaton, which is connected to the signal wire on the thermal switch. This will energize the relay.
  * Terminal 85 will be used to connect the lower power side to ground in the trunk via the OEM bladed ground point.
  * Terminal 30 will be connected to the respective fuse via jumper in the Eaton.
  * Terminal 87 will be connected to 12V power for each respective device


**Thermal Switch**
It interestingly enough has a 12V positive signal and a 12V power connection--essentially it completes the circuit when 180F is read and opens the circuit and uses the small amount of current to trigger the device. 

We'll use a very small amount of power as we're just connecting to terminal 86 on the relays (just enough to energize the relay), so a 5A fuse should be plenty