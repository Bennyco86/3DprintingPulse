# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #347 - 2026-12-20

🔥 Cotton to Wright: Ban Chinese-Made 3D Printers from National Labs - SWARK Today
Cotton to Wright: Ban Chinese-Made 3D Printers from National Labs SWARK Today
Reported by Google News - 3D Printing Viral on Dec 18, 2026.
Read more ? https://news.google.com/rss/articles/CBMimAFBVV95cUxPTEMzOS1pQXlmUUFlMDNsZnBBYVU2UExOcExaSzZPclJYczU1Sktyc1hHLTJ5ajZNc3U1eHg5YjRIcm55TVowcGFpcEZINjFVVEw1UW01UTNEbU5KcnEyNFBhXzlVcGxzaGlJNExudUxrSy1saVVvcFd6NHRBYVdnWDdtaHhLVWtmWDRRU0l6d1lsM3IxWDRXVw?oc=5

💻 AM's Defining Moments #19: COVID-19 and the 'magic bullet in supply chain’
Crisis hits and AM comes to the fore.
Reported by TCT Magazine on Dec 19, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/AM---s-Defining-Moments--10--1.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-19-covid-19-and-the-magic-bullet-in-supply-chain

🖨 Parallax acquires Velo3D Sapphire XC systems for gas turbine development
Velo3D has sold two Sapphire XC large-format metal 3D printing systems to Parallax, which is developing gas turbines for on-site power generation at artificial intelligence data centers.
One system is configured for Inconel 718 and the other for Ti-6Al-4V, and both will support development and manufacturing of critical turbine components, reported by VoxelMatters on Dec 19, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/07/Velo3D-Mears-Corp-01-150x150.jpg
Read more ? https://www.voxelmatters.com/parallax-acquires-velo3d-sapphire-xc-systems-for-gas-turbine-development

🖨 3D Printing Industry review of the year: What was a shorter wait worth in the second half of 2026?
Our look back at the year continues.
Read part one of the 3D Printing Industry Review of 2026 here.
Image ? https://3dprintingindustry.com/app/uploads/2026/09/Unveiling-on-the-Formnext-Asia-Shenzhen-show-floor.-Photo-by-Michael-Petch-scaled-1-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-what-was-a-shorter-wait-worth-in-the-second-half-of-2026-290504

🖨 3D prints that change color at different angles: CMYKForge develops OpticalShift
Grayson Carpenter, the developer behind CMYKForge, has released version 1.0 of his software, which turns a photo or illustration into a full-color 3D print.
The effect comes from stacking thin layers of cyan, magenta, yellow, black and optional white filament on a multi-material FDM printer, reported by VoxelMatters on Dec 19, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/F87EC09C-E9C7-467C-A7B8-C3AACB164B50-150x150.jpeg
Read more ? https://www.voxelmatters.com/3d-prints-that-change-color-at-different-angles-cmykforge-develops-opticalshift

🚀 SWISSto12 completes system critical design review for Astrum Space NEASTAR-1
SWISSto12 has completed the system Critical Design Review (CDR) for NEASTAR-1, a high-power transmission satellite the Swiss company is designing and manufacturing for Astrum Space.
The company’s engineering and program management teams closed out technical actions and finished the review on schedule in 2026, validating the spacecraft design and moving the program into manufacturing, assembly, …, reported by VoxelMatters on Dec 19, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/SWISSto12-NEASTAR-1-01-150x150.jpg
Read more ? https://www.voxelmatters.com/swissto12-completes-system-critical-design-review-for-astrum-space-neastar-1

🦺 3D printing implants directly inside the human body
Researchers from Vilnius University, the University of Stuttgart and the University of Milano-Bicocca have described, in the journal Advanced Science, a control system for laser 3D printing directly inside living tissue.
In their concept, the laser’s parameters would be corrected during printing based on measurements of tissue temperature, the degree of material curing and how … The post 3D printing implants directly inside the human, reported by VoxelMatters on Dec 19, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/IMG_1146-150x150.jpeg
Read more ? https://www.voxelmatters.com/3d-printing-implants-directly-inside-the-human-body

🚀 NASA and Johns Hopkins developing digital twin for tougher 3D printed parts
Teams from NASA’s Langley Research Center and Johns Hopkins University are working together to develop a digital twin computer model that will help predict when and where microstructure flaws occur in 3D printed...
Through a five-year agreement, the partners are aiming to solve reliability issues that currently face 3D printed superalloy rocket and … The post NASA and Johns Hopkins developing digital twin for tougher 3D printed, reported by VoxelMatters on Dec 18, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/nasa-johns-hopkins-2-150x150.jpg
Read more ? https://www.voxelmatters.com/nasa-and-johns-hopkins-developing-digital-twin-for-tougher-3d-printed-parts
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
