# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #330 - 2026-12-03

💻 Fraunhofer Tests Quality Assurance for Granulate 3D Printing
A consortium including the Fraunhofer Institute for Microstructure of Materials and Systems (IMWS) has developed quality assurance solutions for Fused Granulate Fabrication (FGF).
The work was carried out under a project called Quality Assurance in Additive Manufacturing (AddiQ), reported by 3D Printing Industry on Dec 01, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/2026-10-Druckduesenvermessung-150x100.jpg
Read more ? https://3dprintingindustry.com/news/fraunhofer-tests-quality-assurance-for-granulate-3d-printing-257639

🖨 Asian semiconductor company places order for six UpNano 3D printers
The customer already operates multiple UpNano NanoOne systems and will use the new systems for serial production applications.
Reported by TCT Magazine on Dec 02, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/upnano-nano-pro-3d-printers-scaled.png
Read more ? https://www.tctmagazine.com/asian-semiconductor-company-places-order-for-six-upnano-3d-printers

🖨 3D Systems receives multi-unit order worth $9m for SLA 825 3D printing system
The $9m order, 3D Systems says, reflects the strong demand for large-scale and high-precision polymer patterns to support the manufacture of high-performance metal components.
Reported by TCT Magazine on Dec 01, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/Untitled-design--7--2.png
Read more ? https://www.tctmagazine.com/3d-systems-receives-multi-unit-order-worth-9m-for-sla-825-3d-printing-system

🖨 Fraunhofer IGD Makes Metal 3D Printing Simulations Up to 100x Faster
A cast aluminum part with half its surface smoothed by software alone was the centerpiece of the Fraunhofer Institute for Computer Graphics Research IGD’s stand at Formnext 2026.
The part demonstrated Shape Dithering, a patented geometry-processing method from the Darmstadt institute, reported by 3D Printing Industry on Dec 01, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/FormNext_Shape-dithering-propeller-150x100.jpg
Read more ? https://3dprintingindustry.com/news/fraunhofer-igd-makes-metal-3d-printing-simulations-up-to-100x-faster-257388

🖨 Eplus3D Secures New Orders for 50,000 AI Server Cooling Parts
Hangzhou-based metal 3D printing manufacturer Eplus3D and its production partner Toptra Laser Technology have reached 50,000 units in total orders for metal 3D printed liquid cooling components designed for AI servers.
The collaboration centers on liquid cooling manifolds, parts whose complex internal channels and thin-wall enclosed structures can make them difficult to produce through conventional…, reported by 3D Printing Industry on Dec 01, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/12/Cover-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/eplus3d-secures-new-orders-for-50000-ai-server-cooling-parts-257642

🖨 Ottawa’s Equispheres Gets CA$4M from Canadian Government for Metal Powders Capacity
As I just wrote about, governments outside of China keep ramping up their commitment to diversify their critical minerals sources.
You really can’t discuss this story without discussing Canada, as, reported by 3DPrint.com on Dec 02, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/Cover_ehousing.png
Read more ? https://3dprint.com/337934/ottawas-equispheres-gets-ca4m-from-canadian-government-for-metal-powders-capacity

🖨 Gunnison Copper & Guardian Metal Deal Points to What’s Ahead for Metal AM
The West’s attempt to build non-Chinese sources of critical materials continues to be among the most interesting ongoing stories in the global economy.
The plucky originators of industrialization, following decades, reported by 3DPrint.com on Dec 01, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/11/Map-2.png
Read more ? https://3dprint.com/337857/gunnison-copper-guardian-metal-deal-points-to-whats-ahead-for-metal-am

📰 AMT enters administration & ceases trading
DyeMansion and a new business set up by members of AMT management are among the companies continuing to service AMT products.
Reported by TCT Magazine on Dec 02, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/postpro_up_001.jpg
Read more ? https://www.tctmagazine.com/amt-enters-administration-ceases-trading
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
