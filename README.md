# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #328 - 2026-12-01

🔥 Albany ghost gun manufacturer sentenced to 9½ years in prison - Times Union
Albany ghost gun manufacturer sentenced to 9½ years in prison Times Union
Reported by Google News - 3D Printing on Nov 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMimgFBVV95cUxQN2k3dWZHLTd3a1F6RVdLRDlOa19oYjVhNC1PQk5IZk9zUDFrNnZaTDRXOWxMRFJ4T1JNbzVjZUpSVmZBemhJdWVKN2RfdllvdHJBU21aUGQ1ZWFLZDdnYmw0S0tkQUlfdVRuVGhOQ1FUT1VqWTFSN1MxWHMyRHZRRW40aVlSNGFTVXVuZG9vY2hpZ3lRRUJON3N3?oc=5

💻 ORNL’s 3D Printed Tungsten Tiles Survive Live Plasma in Nuclear Reactor Test
Tungsten divertor tiles made by electron-beam powder bed fusion (EB-PBF) have withstood live plasma inside the DIII-D National Fusion Facility.
General Atomics operates the tokamak in San Diego for the U.S, reported by 3D Printing Industry on Nov 30, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/img_am02_01_20261027-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/ornls-3d-printed-tungsten-tiles-survive-live-plasma-in-nuclear-reactor-test-256285

♻️ CR-3D adds direct pellet extrusion with P65X+: Technical Specifications and Pricing - 3D Printing Industry
CR-3D adds direct pellet extrusion with P65X+: Technical Specifications and Pricing 3D Printing Industry
Reported by Google News - 3D Printing on Nov 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMiwwFBVV95cUxNVl85bjNJcWItUzlZNGRSTWF2WW5DN3E5dktJak02UEZrOE1ibnNjQUM1dXh6NTRoODVxdTBwcm9Tel9xREV1TG5SZ1Z1MldNdHI0R0FRdUlFVkZqTGVmaUw4eUtxQXZKcnRJRktwcVpVejJPdnR5a0NobnFyM3hxVDhwNGx2QUVrU1dHX0RWdjFVSXF0R1BLa3AwczI4dTR1bXpEZjZXWGY5Q2owVUUtT1pwOS16ZS1zRmgweXgzaUEyQUE?oc=5

🖨 AM's Defining Moments #1: Chuck Hull invents SLA and the AM industry as we know it
The 'father of 3D printing' founds 3D Systems.
Reported by TCT Magazine on Dec 01, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/11/AM---s-Defining-Moments-2.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-1-chuck-hull-invents-sla-and-the-am-industry-as-we-know-it

🖨 Australian Munitions Plant to Bring In Ceramic 3D Printing with US$10M Queensland Grant
Australian-owned NIOA has been awarded AU$15 million (US$10 million) by the Queensland Government to set up metal and ceramic additive manufacturing (AM) at the Rheinmetall NIOA Munitions facility in Maryborough,...
The grant comes from the state’s AU$180.6 million (US$120.4 million) Sovereign Industry Development Fund and covers part of a AU$29.85 million (US$19.9 million) project…, reported by 3D Printing Industry on Nov 30, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/NIOA_RNM_SIDF_pic_paemx9-1-150x100.jpg
Read more ? https://3dprintingindustry.com/news/australian-munitions-plant-to-bring-in-ceramic-3d-printing-with-us10m-queensland-grant-257551

🖨 One Click Metal Lets PROline Users Print Parts Up to 300 mm Tall With a Retrofit
German metal additive manufacturing supplier One Click Metal has introduced the EXTENDEDpro Module, a new build module that raises the maximum build height of its PROline system to 300 mm.
The achievable height depends on material and part geometry, reported by 3D Printing Industry on Nov 30, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/1794989537516-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/one-click-metal-lets-proline-users-print-parts-up-to-300-mm-tall-with-a-retrofit-257430

🖨 Fraunhofer ILT Repairs Landing Gear Without Replacing It
The Fraunhofer Institute for Laser Technology ILT has developed a process that deposits metal on damaged landing gear components and mechanically finishes it in the same pass.
Called SCaRB, for Simultaneous Coating and Roller Burnishing, it pairs extreme high-speed laser material deposition (EHLA) with a burnishing roller that works the new layer while it is…, reported by 3D Printing Industry on Nov 30, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/fa-legato-bild-2-150x100.jpg
Read more ? https://3dprintingindustry.com/news/fraunhofer-ilt-repairs-landing-gear-without-replacing-it-257526

🖨 We Need To Talk About AVIMETAL
Ever since my colleague Scott Dunham first told me about them years ago, I’ve been fascinated.
You see, there’s an 800-pound gorilla, or should I say panda, in the room,, reported by 3DPrint.com on Dec 01, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/11/avimetal3.jpg
Read more ? https://3dprint.com/336559/we-need-to-talk-about-avimetal
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
