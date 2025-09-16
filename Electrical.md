> [!WARNING]
> I am quite a notice with vehicle wiring, but this was something I conceptualized. The harness is still yet to be built out, so more will be coming. Always verify with other source knowledgeable on the subject or pay a professional if you're uncomfortable. Also, its always best to err on the side of caution with wire gauge sizing--fires happen and that's likely going to be where it starts. 
 
### Concepts
> [!TIP]
> A general wiring diagram can be found [here](Diff_cooler_wiring_diagram.drawio.pdf).

**Summary**

180F Setrab Thermal switch act as our "trigger" to power on the oil pump and the fan. The reason behind this is Mocal and BMW (in the M2 CS Racing technical documentation) specify that circulating 75W140 gear oil while cold can put significant strain on the EOP2 oil pump. 

**Fuse Box and Fuses**
The BMW F-Series rear power distribution box has empty fuses that are already fused, but don't have any devices connected to them. The idea would be to leverage the stock fuse box. This allows power only to be supplied when ignition is on. We would leverage 3 fused positions: 
  1. Setrab 180F Thermal Switch
  2. Mocal EOP2 Oil Pump
  3. SPAL 6.5" Puller Fan  

**Relays**
While the electrical system on BMW F-Series cars have relays already in the mix, we'll be using a relay both for extra protection and to meet the power requirements of the thermal switch (explained below). Additionally, I wanted to ensure each device was on its own fuse, that way if the fan pops the fuse, the pump will still operate. 

  * Terminal 86 will be connected to the thermal switch for signal and to energize the relay.
  * Terminal 85 will be used to connect the lower power side to ground
  * Terminal 30 will be connected to the respective fuse
  * Terminal 87 will be connected to 12V power for each respective device

To explain the logic, the thermal switch will be what energizes the coil and it should close the high power size thus powering the system. 

> [!TIP]
> you could likely go with a 20A relay for the 6.5 SPAL fan and a 15A for the oil pump, but additional overhead doesn't hurt in my opinion and isn't cost prohibitive. 

**Thermal Switch**
It interestingly enough has a 12V positive signal and a 12V power connection--essentially it completes the circuit when 180F is read and opens the circuit and uses the small amount of current to trigger the device. 

We'll use a very small amount of power as we're just connecting to terminal 86 on the relays (just enough to energize the relay), so a 5A fuse should be plenty