# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #335 - 2026-12-08

🔥 NTU Develops Non-Toxic Photoinitiators as TPO and BAPO Bans Spread
Researchers at Nanyang Technological University, Singapore (NTU Singapore) have developed a new class of light-activated compounds called aryl diazirine photoinitiators.
They could replace initiators that some regions are banning over health concerns, reported by 3D Printing Industry on Dec 07, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/ad-photoinitiator-02-web-150x100.jpg
Read more ? https://3dprintingindustry.com/news/ntu-develops-non-toxic-photoinitiators-as-tpo-and-bapo-bans-spread-257752

📷 One 3D Scanner to Rule them All: Bambu, Creality, Revopoint, 3DMAKERPRO, Elegoo and Shining
Frankly, 3D scanning is horrible.
It’s far too difficult, far too time-consuming, and requires too much mesh cleanup afterward, reported by 3DPrint.com on Dec 07, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/pika-1024x483.png
Read more ? https://3dprint.com/338075/one-3d-scanner-to-rule-them-all-bambu-creality-revopoint-3dmakerpro-elegoo-and-shining

📷 Creality Pika Review: Solid 3D Scanning For Smaller Projects - BGR
Creality Pika Review: Solid 3D Scanning For Smaller Projects BGR
Reported by Google News - 3D Scanners on Dec 07, 2026.
Read more ? https://news.google.com/rss/articles/CBMiXkFVX3lxTFBWWEw1UVN3VDE1V1luU1E0bzBER2xwR0FJSzZFdjY0T3pDNVEyWGJQTlNIbEtOek5tRGpxTG12QW1rS3dGR3Z4WGY4bmoxRlNHTktPTzAwekpoUFcwTGc?oc=5

💻 NCDMM secures $7.5 million Army task order
The National Center for Defense Manufacturing and Machining (NCDMM) has received a Phase I task order worth $7.5 million, including a base period and an option, to develop secure, distributed additive manufacturing...
NCDMM will be the prime contractor, with Michigan-based Automation Alley as its partner, reported by VoxelMatters on Dec 07, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/NCDMM-Automation-Alley-150x150.jpg
Read more ? https://www.voxelmatters.com/ncdmm-secures-7-5-million-army-task-order

🖨 FOMAS Group orders new VIGA plant from INTECO to expand MIMETE powder output
FOMAS Group has awarded INTECO a contract to supply a new vacuum inert gas atomization plant for MIMETE, the Italian group’s metal powder production facility.
The new plant will expand MIMETE’s metal powder production capacity and is scheduled to become operational in the second half of 2027, reported by VoxelMatters on Dec 07, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/viga-fomas-group.png-150x150.webp
Read more ? https://www.voxelmatters.com/fomas-group-orders-new-viga-plant-from-inteco-to-expand-mimete-powder-output

🖨 SnowX’s Desktop Metal 3D Printer Hits Kickstarter in 24 Hours
There’s a particular frustration familiar to anyone who’s ever designed a metal part on screen and then tried to get it made.
Even as desktop 3D printing has matured for plastics and resins, producing real metal parts has mostly remained the domain of expensive industrial equipment or outsourced job shops with long lead times, reported by 3D Printing Industry on Dec 07, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/snowx3-150x100.jpg
Read more ? https://3dprintingindustry.com/news/snowxs-desktop-metal-3d-printer-hits-kickstarter-in-24-hours-257767

🖨 NCDMM Leads $7.5M Army Initiative to Stream Encrypted Part Files to Distributed 3D Printers
The National Center for Defense Manufacturing and Machining (NCDMM) has received a Phase I task order worth $7.5M, covering a base period and an option.
The project will show how build instructions protected as intellectual property (IP) can be sent securely to additive manufacturing (AM) equipment at different sites, so that defense components can be…, reported by 3D Printing Industry on Dec 07, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/images-24-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/ncdmm-leads-7-5m-army-initiative-to-stream-encrypted-part-files-to-distributed-3d-printers-257760

🖨 U.S. Army Lab Partners with Trusted Metal on Metal 3D Printer Standards
Army Combat Capabilities Development Command Army Research Laboratory (DEVCOM ARL) has signed several partnership agreements with companies in additive manufacturing (AM), sensing, and energy.
Three of them cover joint development, product evaluation, and commercial licensing: a Cooperative Research and Development Agreement (CRADA) with Trusted Metal LLC on metal laser powder bed fusion (LPBF)…, reported by 3D Printing Industry on Dec 07, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/images-23-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/u-s-army-lab-partners-with-trusted-metal-on-metal-3d-printer-standards-257718
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
