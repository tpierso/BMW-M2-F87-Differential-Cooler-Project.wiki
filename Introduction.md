# 2018 BMW M2 Differential Cooler Build

> [!WARNING]
> This project is still a work in progress. I will be actively updating this as time goes on. 

## Summary
This is a differential cooler build for the BMW M2 F87. The idea was to create a more cost effective and usable solution for F8x road cars looking to implement a cooling configuration similar to the BMW M4 GT4 and BMW M2 CS Racing respectively. 

## Why not just use the M4 GT4 and M2 CS Racing off the shelf products?
While the M2 CSR and M4 GT4 give a good template to start from, there are a few issues with this in particular for the F87 road cars: 
  1. The CSR uses a side window vent to flow air into the inlet box for the radiator, which would mean moving away from the stock safetyglass window, increasing NVH, and also would require cutting and welding of the trunk area. 
  2. The M4 GT4 and CSR trigger the oil pump using the differential temperature probe in the bottom of the sump. This sends a signal that then goes to the FEM to power on the oil pump. The FEM on both cars are actually off the shelf units; however, those units are reprogrammed using MiDiS (BMW Motorsports Diagnostics) and thus this wasn't viable in my opinion.
  3. The BMW parts are natually more expensive than going your own way (although, over time this has proven not to be the case).

### Goals
  - Create a differential cooler that integrates more cleanly without cutting up too much of the car or increasing complexity massive lengths.
  - Trigger pump on after gear oil has reached temperature to increase pump life
  - Implement a quick connect fitting to ease maintenance and gear oil changes.
  - Integrate a long lasting solution that fits nicely under the car.

### Decided strategy
> [!NOTE]
> I am running a Drexler LSD and no longer have the OEM electronic differential or servo motor. 
  1. Use the M2 CSR to mount the oil cooler.
  2. Use a small oil cooler puller fan to augment the fact that we won't be using direct, efficient air cooling from the side window like the CSR.
  3. Integrate a thermal switch in the loop to ensure the pump and fan only power on as needed and when oil is at the desired operating temperature
     > The CSR activates its pump via the FEM at 170F; however, there aren't commercially available thermal switch that is useful here. I decided on a 180F Setrab M12x1.5 unit that fits into the factory temp sensor location on the oil sump and also have provisions for another temp location via a fitting after my oil pump via a AN6 female to male adapter with a 1/8 NPT that will test as well.
  4. Use a quick disconnect for ease of maintenance.
  5. Don't cheap out on components (especially in electrical).
  6. Reduce complexity, but err on the side of reliability and performance.
