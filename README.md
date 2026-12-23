# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #351 - 2026-12-24

🔥 Pentagon Memo Blocks Purchases of Certain Foreign-Linked 3D Printers, With Three Exceptions
Department of War (DOW) has told its contracting officers how to apply the ban on 3D printers tied to China, Russia, Iran, or North Korea.
A memo signed on December 16, 2026, halts covered purchases immediately and requires any office seeking an exception to identify it in its requirements package, reported by 3D Printing Industry on Dec 23, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/1000w_q95-360x240.jpg
Read more ? https://3dprintingindustry.com/news/pentagon-memo-blocks-purchases-of-certain-foreign-linked-3d-printers-with-three-exceptions-290653

📷 SHINING 3D to highlight metrology and EINSTAR scanners at CES 2027
SHINING 3D is preparing to exhibit under two brands at CES 2027 in Las Vegas, with its metrology scanners and its EINSTAR range in separate booths on different campuses.
The show—scheduled for January 6–9, 2027—will see SHINING 3D’s metrology business present at Booth 6376 in the West Hall of the Las Vegas Convention Center, and … The post SHINING 3D to highlight metrology and, reported by VoxelMatters on Dec 23, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Shining-3D-CES-2027-03-150x150.jpg
Read more ? https://www.voxelmatters.com/shining-3d-to-highlight-metrology-and-einstar-scanners-at-ces-2027

📷 3D printing keeps festive train running at Honolulu Zoo
Oceanit used 3D scanning to digitise the original key and within a few hours, was able to 3D print a set of spares to make sure the train keeps running.
Reported by TCT Magazine on Dec 23, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/Train-Keys.jpg
Read more ? https://www.tctmagazine.com/3d-printing-keeps-festive-train-running-at-honolulu-zoo

💻 AIRION uses AM to adapt its AIRUS relief system for U-2 pilots
AIRION has used additive manufacturing to modify its Advanced Inflight Relief Urination System (AIRUS) for female U-2 Dragon Lady pilots at Beale Air Force Base, California.
The system is used by pilots who fly in full-pressure suits at altitudes above 21,300 meters on missions that can exceed 10 hours, reported by VoxelMatters on Dec 23, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/in-flight-bladder-relief-01-150x150.jpg
Read more ? https://www.voxelmatters.com/airion-uses-am-to-adapt-its-airus-relief-system-for-u-2-pilots

🖨 Mastrex and Autodesk collaborate to simplify metal 3D printing workflows
Metal additive manufacturing company Mastrex has announced a collaboration with design and manufacturing software developer Autodesk to introduce Fusion and Netfabb compatibility across its MX Series laser powder bed...
Announced during Formnext 2026, the collaboration aims to simplify the transition from digital design to metal part production, reducing software-related barriers to […], reported by 3D Printing Industry on Dec 23, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/image-4183ce2c-360x240.png
Read more ? https://3dprintingindustry.com/news/mastrex-and-autodesk-collaborate-to-simplify-metal-3d-printing-workflows-290191

🖨 AM's Defining Moments #23: Industry consolidation brings about an M&A saga
Stratasys tries to acquire Desktop Metal, Nano Dimension tries to acquire Stratasys, 3D Systems tries to get in on the act, and in the end, Desktop Metal ends up a Nano business.
Reported by TCT Magazine on Dec 23, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/AM---s-Defining-Moments--13-.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-23-industry-consolidation-brings-about-an-m-a-saga

🖨 Airbus A320 has its first 3D printed PA 2241 FR part
Airbus Atlantic, a subsidiary of Airbus Group that specializes in the production of aerostructures and aircraft seats, recently worked with Materialise to redesign and 3D print a drainage system for the Airbus A320...
The system, originally made of five metal components, was not only consolidated into a single structure but was converted from mostly … The post Airbus A320 has its first 3D printed PA 2241 FR part appeared first on, reported by VoxelMatters on Dec 22, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/3d-printed-sls-pa12-airbus-door-sill-drainage-dark-background-150x150.jpeg
Read more ? https://www.voxelmatters.com/airbus-a320-has-its-first-3d-printed-pa-2241-fr-part

🖨 China exports 7.71 million 3D printers in 11 months, nearly twice the year-earlier total
China exported 7.71 million 3D printers in the first 11 months of 2026 (+95.2% year on year), with a combined value of RMB 20.08 billion (approximately $2.9 billion, +103.9%), according to data from the General...
November alone accounted for 900,000 machines worth RMB 2.55 billion, reported by VoxelMatters on Dec 22, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Infinite-3D-Printer-Factory-Aisle-150x150.jpg
Read more ? https://www.voxelmatters.com/china-exports-7-71-million-3d-printers-in-11-months-nearly-twice-the-year-earlier-total
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
