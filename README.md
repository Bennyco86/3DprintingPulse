# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #333 - 2026-12-06

💻 FITASY wins ISPO Grand Prix for its custom-fit 3D printed recovery shoe
FITASY, an Indianapolis-based footwear technology company, has won the Grand Prix in the Fitness & Wellness category of the ISPO Excellence Awards 2026 in Amsterdam for its Stride 2.0 Custom recovery shoe.
Each pair starts with a smartphone scan of the customer’s feet, from which the company’s AI generates a personalized design that is then … The post FITASY wins ISPO Grand Prix for its custom-fit 3D printed recovery, reported by VoxelMatters on Dec 05, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/260506_Fitasy-Josh-Liendo-campaign-ironori-studio_0048-150x150.jpg
Read more ? https://www.voxelmatters.com/fitasy-wins-ispo-grand-prix-for-its-custom-fit-3d-printed-recovery-shoe

🖨 AM's Defining Moments #5: The RepRap movement & democratisation of 3D printing
A research project culminating a year before the expiration of the original FDM patents ushered in a revolution within 3D printing.
Reported by TCT Magazine on Dec 05, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/11/AM---s-Defining-Moments--3--1.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-5-the-reprap-movement-democratisation-of-3d-printing

💻 Nike and Zellerfeld bring back the Oat colorway on the 3D printed AIRMAX 1000.3
Nike Sportswear is releasing the AIRMAX 1000.3 in an Oat / Arctic Green colorway this December, bringing back the Oat finish from a limited 2025 drop and pairing it with an Arctic Green Air unit.
The shoe is the third iteration of the AIRMAX 1000, the 3D printed sneaker Nike developed in partnership with Hamburg-based … The post Nike and Zellerfeld bring back the Oat colorway on the 3D printed AIRMAX 1000.3, reported by VoxelMatters on Dec 04, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Nike_Airmax_1000_OAT_Stills.KK_floating_stills_01.0143_2-e1796392838734-150x150.jpg
Read more ? https://www.voxelmatters.com/nike-and-zellerfeld-bring-back-the-oat-colorway-on-the-3d-printed-airmax-1000-3

🖨 How Proximity Sensors Enable Automated Build-Plate Calibration
**All examples are based on real incidents from the workplace, shared with the author by the operators who run the machines** The first time I let a printer level itself, I...
Reported by 3DPrint.com on Dec 04, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/2-print-farm-rows-printers.webp
Read more ? https://3dprint.com/337910/how-proximity-sensors-enable-automated-build-plate-calibration

🚀 Ursa Major wins Anduril contract to develop mid-sized solid rocket motor
Ursa Major has won a multimillion-dollar contract from Anduril Industries to develop a mid-sized solid rocket motor (SRM) for future missile systems, making it a second-source SRM supplier for Anduril.
“Bringing on Ursa Major as a second source supplier of solid rocket motors enables our programs and supply chains to scale production for critical munitions,” … The post Ursa Major wins Anduril contract to develop, reported by VoxelMatters on Dec 05, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Anduril-Ursa-Major-150x150.jpg
Read more ? https://www.voxelmatters.com/ursa-major-wins-anduril-contract-to-develop-mid-sized-solid-rocket-motor

🏠 Fraunhofer IFAM Dresden plans SIREN research facility
The Fraunhofer Institute for Manufacturing Technology and Advanced Materials (IFAM) in Dresden is building a research facility for electric motor production with more than €2 million from the Free State of Saxony and...
The project, called SIREN and formally titled “Sovereign and versatile infrastructure for next-generation, resource-independent electric drives”, will be funded … The post Fraunhofer IFAM Dresden plans SIREN research, reported by VoxelMatters on Dec 05, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2023/03/Fraunhofer-150x150.jpeg
Read more ? https://www.voxelmatters.com/fraunhofer-ifam-dresden-plans-siren-research-facility

🦺 MIT builds LUCID, an implantable ultrasound device for brain drug delivery
A team at the Massachusetts Institute of Technology (MIT) has developed LUCID (Long-term Ultrasound-enhanced Convective Injection Device), a brain implant that releases medication from a reservoir while an ultrasound...
The target is glioblastoma, a tumor that frequently regrows after resection, reported by VoxelMatters on Dec 04, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/MIT-Brain-Ultrasound-implant-01-150x150.jpg
Read more ? https://www.voxelmatters.com/mit-builds-lucid-an-implantable-ultrasound-device-for-brain-drug-delivery

🦺 3D medicine printer arrives at a Rotterdam hospital
Dutch research institute TNO and the Erasmus MC medical center have built a 3D printer that produces tablets with a dose, shape and release profile matched to an individual patient.
The machine has been installed at Maasstad Ziekenhuis in Rotterdam, where it will be used for research and for treating the first patients, reported by VoxelMatters on Dec 04, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/IMG_1033-150x150.jpeg
Read more ? https://www.voxelmatters.com/3d-medicine-printer-arrives-at-a-rotterdam-hospital
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
