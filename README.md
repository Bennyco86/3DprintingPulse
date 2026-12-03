# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #331 - 2026-12-04

🔥 More time for the paintbrush: how Windy Ridge Makers scaled their print farm with Bambu Lab
A husband-and-wife craft studio grew to 30 printers while still keeping every fantasy piece hand-painted
Reported by Bambu Lab on Dec 03, 2026.
Image ? https://storage.ghost.io/c/8d/d9/8dd9f85b-21c3-4782-bba8-8778cd8f2f93/content/images/2026/12/BBL-01.jpg
Read more ? https://blog.bambulab.com/more-time-for-the-paintbrush-how-windy-ridge-makers-scaled-their-print-farm-with-bambu-lab

🚨 Creality Arrives at Michaels, Bringing 3D Printing to Makers and DIY Creators
Creality 3D printers, scanners and filaments are now available at select Michaels stores.
Creality, a global leader in consumer 3D printing, announced that its 3D printing products are now available, reported by 3DPrint.com on Dec 03, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/Micheals_KV.jpg
Read more ? https://3dprint.com/338012/creality-arrives-at-michaels-bringing-3d-printing-to-makers-and-diy-creators

📷 SHINING 3D and SAREMCO advance chairside 3D printing - Dental Tribune US
SHINING 3D and SAREMCO advance chairside 3D printing Dental Tribune US
Reported by Google News - 3D Printing on Nov 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMinwFBVV95cUxQMDY0RU5KQXlsRHN4WkluaDRqSEVpeWxnazg3RmdPbTVON2EyY3ltLThORDFRdFh6Z0MzY3ViczhRQ1JCQVVpRnVQdXlwTml1aVR3MFN4QnF4aFMxU1NjRTQzbm01bnJoMElxQkE2MXJkaldHYjVJZ2wycS1faGh6N29HX3hKcXF6ZlNET1FheFNGSVAySHQ0ZHRwbWJpLVU?oc=5

💻 Divergent & Critical Materials Group partner to meet growing demand for domestically produced munitions
Divergent and CMG hope that their partnership indicates that 'modular, automation-driven energetics production, combined with advanced manufacturing, is a viable solution' to an emerging need for the United States...
Reported by TCT Magazine on Dec 02, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/Inside-Divergent-Factory-with-the-Monolith-One.jpg
Read more ? https://www.tctmagazine.com/divergent-critical-materials-group-partner-to-meet-growing-demand-for-domestically-produced-munitions

🖨 Gunnison and Guardian Metal to Test U.S.-Mined Copper-Tungsten for Defense 3D Printing
Arizona-based Gunnison Copper Corp.
and London-headquartered Guardian Metal Resources have signed a 24-month, non-exclusive collaboration framework agreement, reported by 3D Printing Industry on Dec 03, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/1796055540227-150x100.jpg
Read more ? https://3dprintingindustry.com/news/gunnison-and-guardian-metal-to-test-u-s-mined-copper-tungsten-for-defense-3d-printing-257679

🖨 AM's Defining Moments #3: The emergence of SLS technology
The source of AM's first patent wars, SLS technology was a slow burner, but is now an established tool in the manufacturing toolbox.
Reported by TCT Magazine on Dec 03, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/11/AM---s-Defining-Moments--2--1.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-3-the-emergence-of-sls-technology

🖨 Metal Gains Ground, but Polymers Still Dominate the Q3 2026 AM Market
AM Research Q3 2026 Market Data Metal & polymer AM markets · Growth trends and forecasts EXPLORE THE DATA ↗ The latest market figures from Additive Manufacturing Research (AM Research)...
Reported by 3DPrint.com on Dec 03, 2026.
Image ? https://s.w.org/images/core/emoji/17.0.2/72x72/2197.png
Read more ? https://3dprint.com/338023/metal-gains-ground-but-polymers-still-dominate-the-q3-2026-am-market

🖨 3D Printed Electronics OEM UpNano Sells 6 Printers Amidst Global Chip Uncertainty
Progressively throughout this year, I became more and more convinced that NVIDIA’s days of selling chips to China could be numbered.
This has already been on the table for years,, reported by 3DPrint.com on Dec 03, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/high-res-3d-printing-array.png-1024x975.avif
Read more ? https://3dprint.com/337993/3dp-electronics-oem-upnano-sells-6-printers-amidst-global-chip-uncertainty
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
