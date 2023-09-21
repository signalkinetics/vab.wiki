This page describes the manufacture and usage of a VAB node, a node being defined as a single piezoelectric element. 


# Manufacturing

In theory, any piezoelectric device can be used with VAB, as the Van Atta array is not specific to a certain frequency or node type. In VAB however, we use the [SMC5447T40111](https://www.steminc.com/PZT/fr/piezo-ceramic-cylinder-541x47x40mm-17-khz) from STEMiNC as the core radiating element. This is a cylindrical, radial mode piezo with electrodes on the inner and outer surface of the piezo. 

We cannot directly place this piezo in the water for two reasons:
1. The electrodes would short circuit, especially in salty water
2. There are no mounting features on the device

Therefore we put together a "node" that consists of an assembly of o-rings, 3D printed caps, a mounting screw, and a watertight electrical connector. A screenshot of the Solidworks assembly is shown below. 

<figure>
    <img src="images/node_asm.png" width="40%">
    <figcaption style="text-align: center;"><strong>Solidworks node assembly</strong></figcaption>
</figure>

This whole assembly is then placed into a 3D printed "cup" and potted with [SystemThree Clear Coat Low Viscosity Epoxy Resin](https://www.systemthree.com/products/clear-coat-low-viscosity-epoxy-sealer?variant=13268161220&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gclid=Cj0KCQjw27mhBhC9ARIsAIFsETHmgE1pEJquPPcAbR0S1Z0A9T-hMXuRdGky0rFQK4K0pjqLtScaer0aArbCEALw_wcB) to waterproof the entire structure. We also place the uncured assembly into a pressure chamber to remove the bubbles while the eposy cures. 

## Part list

1. 1x [SMC5447T40111](https://www.steminc.com/PZT/fr/piezo-ceramic-cylinder-541x47x40mm-17-khz) 
2. 1x [M4x80mm mounting screw](https://www.accu.co.uk/full-thread-hexagon-bolts/18836-SEBF-M4-80-A2?google_shopping=1&c=2&gclid=Cj0KCQjwsrWZBhC4ARIsAGGUJurGwUdeskaV1k80kAXK-uMbboYd1z11VYswGBUvZrOHLDlFi2WeX3MaAvpjEALw_wcB)
3. 1x M4 nut
3. 1x [Switchcraft 2-pin circular connector receptacle IP67](https://www.digikey.com/en/products/detail/conxall-switchcraft/17282-2PG-300/526171)
4. 1x [Switchcraft 2-pin overmolded circular connector female IP67](https://www.digikey.com/en/products/detail/conxall-switchcraft/CA162802S07990/7219632?s=N4IgTCBcDaIMIEECMA2MAOADGAypg7AJyGYgC6AvkA)
5. [SystemThree Clear Coat Low Viscosity Epoxy Resin](https://www.systemthree.com/products/clear-coat-low-viscosity-epoxy-sealer?variant=13268161220&currency=USD&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gclid=Cj0KCQjw27mhBhC9ARIsAIFsETHmgE1pEJquPPcAbR0S1Z0A9T-hMXuRdGky0rFQK4K0pjqLtScaer0aArbCEALw_wcB). You'll need about 100 mL of part A and 100 mL of part B. 
6. [Universal Mold Release](https://www.amazon.com/Smooth-Universal-Mold-Release-fl/dp/B004BNHLOK). This is for removing the cup after potting with epoxy. 
6. 1x 3D printed top cap. The filename in the `node` folder is `PAB2_base_spring_top.SLDPRT`
7. 1x 3D printed bottom cap. The filename in the `node` folder is `PAB2_base_spring_bottom.SLDPRT`
8. 1x 3D printed assembly cup. The filename in the `node` folder is `testhelix_6080.SLDPRT`
8. 2x [1.739" ID O-Rings](https://www.mcmaster.com/9452K118/). These are to seal the piezo in between the compression of the top and bottom caps

## Step by step manufacturing

1. 3D print the top and bottom caps and the cup. 30% infill should be fine. 
2. Take the piezo and solder a red wire to the INNER terminal and a black wire to the OUTER terminal. Although it won't matter for a single piezo, the consistency of the terminal polarity across piezos in the Van Atta array is critical, if done incorrectly this can hurt the performance of the Van Atta. 
3. Attach the switchcraft panel mount connector to the top cap and tighten 1 turn beyond finger tight with the supplied plastic nut. 
4. Thread the black wire (the outer terminal) through the hole in the top cap, inserting from the top of the cap to the bottom of the cap. This is done so that the black wire can attach to the panel mount connector's solder cup which is internal to the completed assembly. 
5. Place one o-ring around the lip of the bottom cap and place the piezo on top of the o-ring, with the wires facing up. 
6. Place one o-ring around the lop of the top cap. 
7. Solder the red and black wires to the two solder cups of the panel mount circular connector. IMPORTANT: remember the polarity and keep it consistent for the rest of the nodes you manufacture. With VAB, we use the convention that when looking at the circular connector from the TOP (where the female plug connects), the positive terminal is on the left. 
8. Mate the caps, o-ring, and piezos together and place the 80mm M4 screw through the entire assembly from the bottom up. Screw the nut in finger tight. 
9. Tighten the mounting screw from the bottom BY HAND. Do NOT overtighten, or you will change the piezo properties or break the 3D printed cap. For consistent manufacturing across nodes, we recommend using a torque wrench and tightening to the same torque every time. 
10. Apply mold release to the inside of the cup. If this step is skipped you will have a hard time removing the cup. 
10. Place this entire assembly into the cup. We recommend offsetting the assembly from the bottom of the cap by about 1 cm to leave room for the epoxy to flow underneath the assembly and seal the bottom. 
11. Mix the 100 mL of part A and 100 mL of part B of the SystemThree epoxy thoroughly. Pour the epoxy into the cup being careful not to spill any into the jack of the circular connector. DO NOT FILL BEYOND THE HEIGHT OF THE MOUNTING NUT FOR THE CONNECTOR. 
12. RECOMMENDED: Place the cup into a pressure chamber to 30 psi. Let cure for at least 24 hours. 
13. Take the cured assembly out of the pressure chamber. Remove the cup by breaking the spiral perforation and unwinding the 3D printed cup. 

We also recommend waiting another 48 hours after removing from the pressure chamber for the epoxy to permanently cure. From the time its taken out of the pressure chamber to 36 - 48 hours later we have noticed the epoxy hardens quite a bit, changing the node's impedance. 

# Usage

For VAB usage of the node, see the [Backscatter](Backscatter) section of this wiki. As a transmitter, the max input power is about 10W. 