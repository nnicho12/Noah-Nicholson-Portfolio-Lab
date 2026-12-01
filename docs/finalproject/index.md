# Final Project – Phone Heat Shield

## Part 1



## Research

### Spiral Design Process

The spiral design is a four step repeating process that consists of 1. Planning/Analysis, 2. Risk Evaluation, 3. Development and Testing, 4. Review and Planning Next Iteration. This process will be used in my project to help me focus in on one issue per iteration. For example, I might start with just designing for the area the shield needs to cover off in order to maximize the heat deflection. From there, I can then start with designing the mount, will a slide fit be better than a snap fit? How will that effect my tolerances? These are problems that will be more effectively solved through this process if I apply it correctly.

### FDM Anisotropic

FDM parts are naturally Anisotropic because of how the printing is completed. The printing is done, layer by layer vertically meaning that the forces acting on one axis may cause a different reaction than that of forces acting on a different axis. Because my prototype is going to be loaded vertically, it would be beneficial for me to print my part with the beads moving horizontally, this is because the binding force between the bead layers is not going to be placed under near as much force this way. The mount for the holder can rotate 180 degrees either way. To combat this change in load on the part due to gravity. maybe I could print with diagonal bead layers. This would reduce the overall stress that will occur on the part.

### SLA Shrkinage

SLA shrinkage happens when the resin is undergoing curing. This is because when curing, the resin undergoes a chemical reaction that reduces the overall volume of the print, this is how it hardens. The tolerances will increase as the size increases but is often at around +/-0.1mm-0.2mm for smaller prints. The print will shrink 2-7% overall during curing. This could be the best method for my print due to resin not being nearly as anisotropic as FDM, this would solve the issue of having the print needing to be able to rotate 180% and maintain structural integrity.

### Laser Cut Kerf

Kerf is the width of the material removed from the print due to the heat melting/vaporizing away. Not only is the material removed and therefore altering the fit of the parts. It can also make the surface finishes uneven. Due to fact that the laser cutting kerf opens the tolerances and makes most features larger than intended for. It can make it difficult to calculate the right dimensions for a joint fit. Calculating the kerf offset of the cutter can make help account for the kerf and make snap and slide fits work.

## Problem Definition 

### Phone holder

Phone will overheat when driving in cold weather due to the heater being on. Since the phone holder is clipped to the vent that produces the heat, the phone will be overheated causing my navigation and music to fail.

### Toiletries Holder

I currently have some of my toiletries scattered on my vanity and it unorganized. I could try and create something that could hold or maintain organization within this area.

### Air Tag Holder

I have an air tag in my backpack and car, however in the even that my car would be stolen, the air tag is not hidden well enough to prevent it from being seen and removed. I could create something that would allow me to place the air tag in a more secure and hidden area.
## Problem to Solve

While driving in my car, I have my phone placed on a phone holder that uses a clamp to hold the phone, this is then slide fit onto the driver facing vents on the center console of my car. This works great most times of the year; However, as it gets colder I am starting to use hot air as oppose to cold air in my car for my comfort. This creates a problem for a heat sensitive phone if it is placed on the heating vent. I need to find a way to reduce the effect of the heat from the vent onto my phone.

## Problem Solution

I want to create a heat shield that will be placed in between the phone and the vent. The material used will need to be a good insulator to minimize the heat that escapes to the other side of the shield and heats up my phone. The heat shield itself will not be a challenge to create, the challenge will lay in the design of the fit for the heat shield. There is little space to work with and the phone clamp presents a small surface area to work with in terms of fitting.

## Concept Development

<img width="500" height="750" alt="Screenshot 2026-11-23 172039" src="https://github.com/user-attachments/assets/f0cf802b-695f-49ef-b925-f11bf92eaf1b" />

<img width="1000" height="500" alt="Screenshot 2026-11-23 173112" src="https://github.com/user-attachments/assets/b06a7fc4-9d89-42ed-aae3-8425ca265968" />

## Testing Critical Features

<img width="750" height="400" alt="Screenshot 2026-11-22 134733" src="https://github.com/user-attachments/assets/7abd7f02-3519-4bb8-84af-b49fa7cce32b" />

This was a test for a sliding fit with only SLA. I ran into an issue with this because of the shrinkage and tolerances of the fit in comparison to the tolerances of the printer. I found that I need to gauge my fits differently based on the printer's tolerances and not only the fit type's tolerance.
## Video Presentation

[Video Presentation](FPvid1.mp4)

## Part 2

## Worksheet
<img width="600" height="700" alt="Screenshot 2026-11-30 164811" src="https://github.com/user-attachments/assets/20ff4068-7d87-4d07-af43-20e024b2710d" />
<img width="1190" height="740" alt="Screenshot 2026-11-30 164817" src="https://github.com/user-attachments/assets/9d0c712b-ff64-48df-8106-25110ca45364" />

<img width="600" height="600" alt="Screenshot 2026-11-30 164824" src="https://github.com/user-attachments/assets/c2a7727e-da26-42ec-a258-c63ab52788a8" />
<img width="1198" height="734" alt="Screenshot 2026-11-30 164829" src="https://github.com/user-attachments/assets/da9ca249-5ac9-4635-8371-94dd7788d417" />

<img width="600" height="600" alt="Screenshot 2026-11-30 164833" src="https://github.com/user-attachments/assets/c3680b61-f178-4a6d-86d9-73e593d3ff19" />
<img width="1152" height="752" alt="Screenshot 2026-11-30 164837" src="https://github.com/user-attachments/assets/fc5ba5b9-fc2f-4301-9d68-27319887beb7" />

One topic that came up a lot on these were the idea of temperature effecting the properties of the materials. To address this, I made modifications to improve the stability under heat. First, I made the infill in the PLA center rotator Gyroid. This infill created the most structural stability while having maximum free space to all for heat to dissipate. Additionally I added hollow flanges to reduce the conduction of heat on the edge of the model.

## Refinement

<img width="500" height="700" alt="Screenshot 2026-11-24 120126" src="https://github.com/user-attachments/assets/fb933b15-8f04-4081-b316-0a5bec179b76" />

I had this as the original design for my outer part of my heat shield. The prongs as you can see are very long and that was in order to support the vertical load of the model when it is rotated 180 degrees.

<img width="700" height="500" alt="Screenshot 2026-11-24 120209" src="https://github.com/user-attachments/assets/cea4dac9-d090-498f-9fb1-a3837c41f80d" />

The issue with this design was that during the washing process it was hard to remove all the wet resin from the interior of the opposing side that would fit those prongs into it. Because of this, during the curing process the wet resin stayed and solidified in the interior and made the fit unsuccessful.


<img width="550" height="500" alt="Screenshot 2026-11-24 120216" src="https://github.com/user-attachments/assets/71898c72-ce58-4a0d-8234-cd5853c8bfa1" />

My solution to this problem was to reprint but use a smaller prong size. Additionally after the washing process I made sure to shoot more IPA down the hollowed slots for the prongs to make sure that there was no excess resin still residing there before I cure the print. This would reduce the resistance to the vertical load when the model is rotated but it solved my main issue that I ran into. 

## Documentation

<img width="1014" height="526" alt="Screenshot 2026-11-30 191135" src="https://github.com/user-attachments/assets/edd2813a-358a-436d-b671-32d63ed7bacf" />

These are the parts that will be used along with the holder holder that will be used as well.

<img width="1010" height="540" alt="Screenshot 2026-11-30 191150" src="https://github.com/user-attachments/assets/0f0a2605-cc93-49b9-83b0-d9b0b4241f02" />

Place the center pieces into the matching exterior piece of the heat shield, make sure that the pieces are sat as centered as possible to make the phone holder fitting easier. However the pieces will slide to fit accordingly if they are slightly off centered

<img width="1020" height="790" alt="Screenshot 2026-11-30 191158" src="https://github.com/user-attachments/assets/8703d0b5-7917-4595-a138-bc54b3f20fc5" />

Place one end of the heat shield onto the phone holder by the none rotating piece of the phone holder. Makes sure that the heat shield's center and exterior piece are still slide fit together correctly.

<img width="1030" height="676" alt="Screenshot 2026-11-30 191210" src="https://github.com/user-attachments/assets/276d00d1-12ac-41e6-9856-42d0a20e8ab7" />

Then finally, place the opposing side of the heat shield onto the phone mount, make sure that the prongs are fit into both receiving ends of the opposing side of the heat shield.

<img width="500" height="750" alt="Screenshot 2026-11-24 120056" src="https://github.com/user-attachments/assets/337e965c-dd73-4d57-bc2a-bdf6ea920655" />

This is the final product fully assembled with the phone holder in place.

<img width="300" height="600" alt="Screenshot 2026-11-24 120112" src="https://github.com/user-attachments/assets/61a78980-01d3-4146-a0e6-65dcfce0a927" />

This is the final product with the phone in place inside the phone holder.

## Presentation Preparation

<img width="950" height="500" alt="Screenshot 2026-11-30 193737" src="https://github.com/user-attachments/assets/63f7094a-4432-4bc9-a39b-fb800a99a1df" />

## CAD Files

Assembly: [Final Assembly](FPAssm1.SLDASM)

Center Piece Bottom: [Center Piece Bottom](FPCenterBottom3.SLDPRT)

Center Piece Top: [Center Piece Top](FPCenterTop3.SLDPRT)

Exterior Right: [Exterior Right](FPRight3.SLDPRT)

Exterior Left: [Exterior Left](FPLeft3.SLDPRT)

## Resources
[GeeksForGeeks](https://www.geeksforgeeks.org/software-engineering/software-engineering-spiral-model/)
[BirdView](https://birdviewpsa.com/blog/upward-spiral-spiral-project-management-method/)
[FormLabs](https://formlabs.com/white-papers/form-4-design-guide/?utm_source=chatgpt.com)
