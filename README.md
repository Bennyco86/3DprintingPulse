# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #357 - 2026-12-30

💻 2026: A new era of multi-color 3D printing is here
One of the big trends in consumer 3D printing this past year has been desktop multi-color 3D printing.
The ability to print in full-color has of course existed for decades, with technologies like 3D Systems’ binder jet approach, Stratasys’ PolyJet process, and Mimaki’s full-color inkjet printing being used for a range, reported by VoxelMatters on Dec 29, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/multi-color-3d-printing-150x150.jpg
Read more ? https://www.voxelmatters.com/2026-a-new-era-of-multi-color-3d-printing-is-here

🖨 DISCMAM project cuts repair time by about 64% in laser DED demo
The DISCMAM consortium, wrapping up final validation of the European Defence Fund (EDF) project which ran from December 2023 to November 2026, has reported a reduction of approximately 64% in overall repair time...
Project … The post DISCMAM project cuts repair time by about 64% in laser DED demo appeared first on VoxelMatters - The heart of additive manufacturing.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/DISCMAM-01-150x150.jpg
Read more ? https://www.voxelmatters.com/discmam-project-cuts-repair-time-by-about-64-in-laser-ded-demo

🖨 3D Printing Industry review of the year: July 2026
Almost two years after BigRep reached the Frankfurt Stock Exchange, three of its existing investors were preparing to take its printer business private.
Our July analysis of BigRep’s proposed restructuring examined a plan approved by its management and supervisory boards on 29 June, reported by 3D Printing Industry on Dec 29, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2023/07/Nano-Dimension-offices-in-Munich.-Photo-by-Michael-Petch-1.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-july-2026-290793

🖨 ASTRO America Wins Army Subcontract to Qualify Large-Scale 3D Printed Parts for Helicopter Sustainment
The Applied Science and Technology Research Organization of America (ASTRO America), a nonprofit research institute and think tank, has received a subcontract to adapt large-scale metal additive manufacturing (metal...
Army helicopter sustainment, reported by 3D Printing Industry on Dec 29, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/images-23-360x240.jpeg
Read more ? https://3dprintingindustry.com/news/astro-america-wins-army-subcontract-to-qualify-large-scale-3d-printed-parts-for-helicopter-sustainment-290812

🖨 EU Defense Project Cuts Part Repair Time by 64% With Robotic Metal 3D Printing
The European Union-funded DISCMAM project has validated metal additive manufacturing (AM) systems intended for repairing equipment and producing spare parts during defense field operations.
In one repair demonstration, the consortium reported cutting overall repair time by approximately 64% compared with a conventional manual workflow, reported by 3D Printing Industry on Dec 29, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/DISCMAM-Project-Final-Meeting-2048x1536-1-360x240.jpg
Read more ? https://3dprintingindustry.com/news/eu-defense-project-cuts-part-repair-time-by-64-with-robotic-metal-3d-printing-290814

🖨 Precixion and Purdue University sign metal 3D printing research agreement
and Purdue University have signed a memorandum of understanding that sets a five-year framework for joint research in metal additive manufacturing.
The agreement focuses on reactive materials such as magnesium, aluminum and titanium, and on refractory materials such as tungsten, reported by VoxelMatters on Dec 28, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Precixion-P300-150x150.jpg
Read more ? https://www.voxelmatters.com/precixion-and-purdue-university-sign-metal-3d-printing-research-agreement

🖨 OENOFIL: The 3D Printing Filament That Gives Winemaking Leftovers a Second Life
In southwestern France, not far from Bordeaux, the French company METAY 3D transforms grape pomace from estates into 3D printing filament.
Its OENOFIL brand is produced variety by variety, and estate by estate, through an entirely French supply chain, reported by 3D Natives on Dec 28, 2026.
Image ? https://www.3dnatives.com/en/wp-content/uploads/sites/2/2026/12/Oenofil_cover.jpg
Read more ? https://www.3dnatives.com/en/oenofil-the-3d-printing-filament-that-gives-winemaking-leftovers-a-second-life

🖨 The $5,000 Metal Printer and the Next American Garage Revolution
My best friend and I have spent the better part of the past ten years praying to whatever manufacturing gods will listen for a metal 3D printer that costs less...
Reported by 3DPrint.com on Dec 28, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/ML-fabricating-wind-generator-1024x768.jpg
Read more ? https://3dprint.com/339355/the-5000-metal-printer-and-the-next-american-garage-revolution
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
