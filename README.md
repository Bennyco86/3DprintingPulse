# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #353 - 2026-12-26

🔥 Pentagon bans the military from buying Chinese 3D printers - Pasquale Pillitteri
Pentagon bans the military from buying Chinese 3D printers Pasquale Pillitteri
Reported by Google News - 3D Printing on Dec 25, 2026.
Read more ? https://news.google.com/rss/articles/CBMimAFBVV95cUxQYkthR1dDY055Q2MyVEh5R1RvTW1ra0RKTlh1T1E1VlA1MlRvbHdpMWtuekdCMUNmTXZZMWxhYXFINF9aelNORmswRktydnFjMmNxQ1BtNW8xS3J1XzlXOWEwT3JyOU9SVExLYXdKZ0tQWjF6N3BFUVNFRmE3aGRnbEJkQkVHR1NWZmF3TDZTY3B6eGdYNlZMVw?oc=5

💻 Autonomous Warfare Part 1: State of Art
In 2020, I started a 17-part series on Drone Swarms.
Two years before Russia’s invasion of Ukraine proved the thesis that drone swarms would forever change war, we detailed the, reported by 3DPrint.com on Dec 24, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/10/drone3.png
Read more ? https://3dprint.com/335828/autonomous-warfare-part-1-state-of-art

🖨 2027 Outlook & Predictions: Desktop Material Extrusion
The fastest-growing segment in additive manufacturing is desktop material extrusion.
This competitive segment has been jolted by a new software-centric approach to digitizing extrusion, reported by 3DPrint.com on Dec 25, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/advanced3d-768x1024.webp
Read more ? https://3dprint.com/337754/2027-outlook-predictions-desktop-material-extrusion

📰 2026: A year of VoxelMatters hardware & materials reviews
Before we head into the new year, we want to take the opportunity to look back at 2026 to highlight some particularly insightful pieces by the VoxelMatters team.
In this retrospective, we’re featuring a series of hardware and materials reviews by Davide Sher and Edward Wakefield, who tested out various products this year and covered … The post 2026: A year of VoxelMatters...
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/voxelmatters-reviews-1-150x150.jpg
Read more ? https://www.voxelmatters.com/2026-a-year-of-voxelmatters-hardware-materials-reviews

🦺 SpaceMD bioprints vascular tissue aboard the International Space Station
Space Microgravity Development LLC (SpaceMD), a wholly owned subsidiary of Redwire Corporation, has 3D bioprinted vascular tissue in microgravity aboard the International Space Station.
The tissue was made from cells donated by patients with progeria, a rare genetic disorder that causes premature aging, and the samples were returned to Earth for analysis in November, reported by VoxelMatters on Dec 25, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/SpaceMD-Vascular-Tissue-Bioprint-in-Space-02-150x150.jpg
Read more ? https://www.voxelmatters.com/spacemd-bioprints-vascular-tissue-aboard-the-international-space-station

🏠 NeVA, 3D printed housing modules made 100% from local materials
Known for its sustainability-focused designs, Bologna-based architecture firm Mario Cucinella Architects (MCA) is once again pushing the envelope when it comes to green building.
In its latest project, NeVA, MCA has created an innovative 3D printed housing system that uses locally sourced building materials and draws inspiration from traditional Mediterranean abodes, reported by VoxelMatters on Dec 24, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/mca-neva-1-150x150.jpeg
Read more ? https://www.voxelmatters.com/neva-3d-printed-housing-modules-made-100-from-local-materials

📰 Quantum Systems reaches $11bn valuation in Series D extension
Quantum Systems has signed the first closing of an extension to its Series D funding round at a valuation of $11 billion.
The Munich-based company, which develops and manufactures unmanned systems for defense and security customers, reported demand from new investors and existing shareholders as a key driver for the extension, reported by VoxelMatters on Dec 24, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/11/Quantum-Systems-drone-05-150x150.jpg
Read more ? https://www.voxelmatters.com/quantum-systems-reaches-11bn-valuation-in-series-d-extension

🦺 Jacobs Institute receives FDA clearance for 3D printed anatomical models
The Jacobs Institute (JI), a nonprofit medical device innovation center based in Buffalo, New York, has received US Food and Drug Administration (FDA) 510(k) clearance for its patient-specific 3D printed anatomical...
The models are intended for diagnostic purposes in cardiovascular and neurological anatomy, reported by 3D Printing Industry on Dec 24, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/The-Jacobs-Institute-360x240.jpg
Read more ? https://3dprintingindustry.com/news/jacobs-institute-receives-fda-clearance-for-3d-printed-anatomical-models-290683
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
