# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #337 - 2026-12-10

🔥 Markforged Sweden, formerly Digital Metal, declares bankrupt
Helsingborg District Court declared Markforged Sweden AB bankrupt on November 24, 2026.
The company, based at Verkstadsgatan 12 in Höganäs, Sweden, is the former Digital Metal, the metal binder jetting business that Markforged acquired from Höganäs AB in 2022 and that Nano Dimension took over when it, reported by VoxelMatters on Dec 09, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2022/05/Digital_Metal_DMP-PRO_metal_binder_jet_MBJ_3D_printer-2022-05-18-at-00.05.03-150x150.jpg
Read more ? https://www.voxelmatters.com/markforged-sweden-formerly-digital-metal-declares-bankrupt

📷 The Best 3D Scanners of 2026? The 2026 3DPI Awards Shortlist - 3D Printing Industry
The Best 3D Scanners of 2026?
The 2026 3DPI Awards Shortlist 3D Printing Industry, reported by Google News - 3D Printing on Dec 09, 2026.
Read more ? https://news.google.com/rss/articles/CBMipgFBVV95cUxPSGFfcmJxVmNNWGdlTVlwTE5JNTlhaXZ1NHJKVFdmYWtHV3o3RV9zakhpYWI1RldXdHB2LUp5RjdiWGdJVGNZYXg2VzczUVRpaUNlaFBEV2xvUXNFNlM1WFViUFE3Skd1OWFMd2FVa2U2NWt0QnJmUFh6TV8xOTB1cUNtYVpqY05DN0M5RG9zeEhuOTZCb3hkb1BIdXVkLU9QRWNvaGh3?oc=5

💻 VoxelMatters Energy AM Focus 2026 eBook
Our 2026 Energy AM eBook is a prescient publication that reflects the growing importance of advanced manufacturing processes like AM in the power generation and energy sectors.
This growth makes perfect sense: as the global energy sector seeks to increase efficiency and strengthen supply chains, AM processes offer answers that few other production approaches can … The post VoxelMatters...
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Energy-AM-2026-eBook-Feature-Image-150x150.png
Read more ? https://www.voxelmatters.com/voxelmatters-energy-am-focus-2026-ebook

🖨 Johns Hopkins develops 3D printing method for 27-micron walls
Researchers at Johns Hopkins University have developed a material extrusion 3D printing process capable of producing walls as thin as 27 micrometers while reducing surface imperfections, such as roughness and...
Announced by the university on November 23, the method, known as line-extrusion 3D printing (LE3DP), combines a specially designed nozzle […], reported by 3D Printing Industry on Dec 10, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Line-Extrusion-Nozzle-Types-980x654-1.jpg
Read more ? https://3dprintingindustry.com/news/johns-hopkins-develops-3d-printing-method-for-27-micron-walls-290187

🖨 Hi3D AI V3.0 Flash Generates 3D Models in 18 Seconds for Under a Cent
If you’ve spent any time around desktop 3D printing, you know the bottleneck has shifted.
The printer is no longer the slow part, reported by 3D Printing Industry on Dec 09, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/20261205-002556.jpg
Read more ? https://3dprintingindustry.com/news/hi3d-ai-v3-0-flash-generates-3d-models-in-18-seconds-for-under-a-cent-290157

🖨 Tasmania Mines, CSIRO and AMCRC collaborate on $1.5m tungsten powder project
Tasmania Mines, Australia’s national science agency CSIRO and the Additive Manufacturing Cooperative Research Centre (AMCRC) have together started a two-year, A$1.5 million ($983,000) research project to establish a...
The partners want to cut Australian manufacturers’ dependence on overseas suppliers for a material used in advanced manufacturing, energy and defense, reported by VoxelMatters on Dec 09, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/AMCRC-01-150x150.jpg
Read more ? https://www.voxelmatters.com/tasmania-mines-csiro-and-amcrc-collaborate-on-1-5m-tungsten-powder-project

🖨 ADDMAN to bring online 21 additional EOS metal additive manufacturing systems in 2027
The order comprises 20 EOS M 400-4 systems and a single large-format AMCM M 4K system.
Reported by TCT Magazine on Dec 09, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/System_EOS_M400-4_new_weiss_rechts_Grenzebach_noBG.1989b9a8--1-.png
Read more ? https://www.tctmagazine.com/addman-to-bring-online-21-additional-eos-metal-additive-manufacturing-systems-in-2027

🖨 ADDMAN commits to 21 EOS metal AM systems for 2027
ADDMAN has committed to purchasing 21 industrial metal additive manufacturing systems from EOS for installation in 2027, expanding a working relationship between the two companies that stretches back more than five...
The order covers 20 four-laser EOS M 400-4 systems and one large-format AMCM M 4K system, reported by VoxelMatters on Dec 09, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/ADDMAN-EOS-01-150x150.jpg
Read more ? https://www.voxelmatters.com/addman-commits-to-21-eos-metal-am-systems-for-2027
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
