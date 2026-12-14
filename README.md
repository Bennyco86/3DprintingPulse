# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #341 - 2026-12-14

💻 Britain’s ability to 3D-print battlefield spares could be ‘switched off overnight’ if China blocks supplies, manufacturer warns LBC - www.lbc.co.uk
Britain’s ability to 3D-print battlefield spares could be ‘switched off overnight’ if China blocks supplies, manufacturer warns LBC www.lbc.co.uk
Reported by Google News - 3D Printing on Dec 14, 2026.
Read more ? https://news.google.com/rss/articles/CBMiiwFBVV95cUxQcE1meEVUWm83MTFpdjRIaFBHNDlJb1BFa0hOMTZDU1lDSk1CY19iaGZaWURnQmE5ZkdfMGlOakR1U1hYeFlpdGNGR3VUUTgxQk5MMEotS21OOWpmaUJXbllCUlJTWF8wUzNOclpIVlhlblhVR3hIVzE0MnRQdlJUVWdZYk9ZalVSTlNR?oc=5

♻️ Duffy London Surface Table Returns: 3D-Printed From Recycled Wood in an Edition of 20 - stupidDOPE
Duffy London Surface Table Returns: 3D-Printed From Recycled Wood in an Edition of 20 stupidDOPE
Reported by Google News - 3D Printing on Dec 14, 2026.
Read more ? https://news.google.com/rss/articles/CBMieEFVX3lxTE5lRXBYREQ0ZVNQUGhtMG9xWVI3X05PSlVEVHd0MmpTMHhaT1Q3NURqRmlxRTRXS2VsV0ZuR1NIOHAyT0g1NC1rS0dGM0M1M0RSaU5vYjMtQ25ta2ZPVW5rX3ZIOFNWTWdoY0R6czNSQ0xMNTVobmpKaQ?oc=5

🖨 AM's Defining Moments: Wildcard Choice - 200 large-scale 3D-printed books push the boundaries of SLS
As chosen by Jonathan Rowley, Additive Companion
Reported by TCT Magazine on Dec 14, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/AM---s-Defining-Moments--9-.png
Read more ? https://www.tctmagazine.com/am-defining-moments-wildcard-choice-200-large-scale-3d-printed-books-push-the-boundaries-of-sls

🖨 $1.5M Project Aims to Produce Australian Tungsten Powder for 3D Printing
Tasmania Mines, the Commonwealth Scientific and Industrial Research Organisation (CSIRO), and the Additive Manufacturing Cooperative Research Centre (AMCRC) have started a two-year, $1.5 million project to produce...
Advanced manufacturing, energy, and defense all rely on tungsten, reported by 3D Printing Industry on Dec 14, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/tasmines-and.jpg
Read more ? https://3dprintingindustry.com/news/1-5m-project-aims-to-produce-australian-tungsten-powder-for-3d-printing-290337

🖨 Penn State researchers build model that predicts metal parts failures
Researchers in Penn State’s College of Earth and Mineral Sciences have developed a computational model that uses data from simple test samples, or coupons, to predict how complex metal parts made by additive...
The model calculates the largest pore a part could tolerate at each location under a … The post Penn State researchers build model that predicts metal parts failures appeared first on VoxelMatters - The heart of...
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Penn-State-metal-failure-model-01-150x150.jpg
Read more ? https://www.voxelmatters.com/penn-state-researchers-build-model-that-predicts-metal-parts-failures

🖨 America Makes set its 2027 Additive in Steel Competition
America Makes has scheduled its 2027 Additive in Steel Competition for April 13-14 in Detroit, where university teams are set to test and present everyday carry multi-tools produced with steel-based metal additive...
The competition is set to run during the organization’s spring Technical Review and Exchange (TRX), held April 13-15 and co-located with RAPID … The post America Makes set its 2027 Additive in Steel Competition, reported by VoxelMatters on Dec 13, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/01/America-Makes-facility-face-150x150.jpg
Read more ? https://www.voxelmatters.com/america-makes-set-its-2027-additive-in-steel-competition

🖨 3D MicroPrint’s Avi Cohen on the Untapped Potential of Metal Micro 3D Printing
Back in 2021, we interviewed 3D MicroPrint about their micro-printing focus on 316L and 17-4PH steel.
Now that industry veteran Avi Cohen has joined 3D MicroPrint, we thought it was a, reported by 3DPrint.com on Dec 14, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/Avi-Cohen-VP-Sales-Left-and-Knut-Hentschel-CEO-and-Managing-Director-right-NEW.jpg
Read more ? https://3dprint.com/338480/3d-microprints-avi-cohen-on-the-untapped-potential-of-metal-micro-3d-printing

📰 Elastic Interface Updates N3X Line with 3D Printed Seat Pads for Rides Over Eight Hours
Elastic Interface has added two seat pads, the VEGA N3X and the ZENITH N3X, to its N3X line of 3D printed cycling chamois.
Designed and developed in Italy, the models are updated versions of the GAMMA N3X and SIRIO N3X platforms, and the company rates them for rides lasting more than eight hours, reported by 3D Printing Industry on Dec 14, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Vega-N3X-Women-Exploded-1024x672.jpg
Read more ? https://3dprintingindustry.com/news/elastic-interface-updates-n3x-line-with-3d-printed-seat-pads-for-rides-over-eight-hours-290278
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
