# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #338 - 2026-12-11

🔥 NexusAM raises $4.6m ahead of commercial roll-out of proprietary quality assurance platform in 2027
The company's AI-powered product has been developed to enable real-time defect detection and digital inspection of metal 3D-printed parts.
Reported by TCT Magazine on Dec 10, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/Nexus_impeller-defect-labeled_1.png
Read more ? https://www.tctmagazine.com/nexusam-raises-4-6m-ahead-of-commercial-roll-out-of-proprietary-quality-assurance-platform-in-2027

📷 Revopoint Miraco 2: Unboxing & First Test - Standalone 3D Scanner - YouTube
Revopoint Miraco 2: Unboxing & First Test - Standalone 3D Scanner YouTube
Reported by Google News - 3D Scanners on Dec 10, 2026.
Read more ? https://news.google.com/rss/articles/CBMiQkFVX3lxTE0wS3RhYzI4ZVZtZzNBNmlWNFN5S0tEUGpZUVF0a0VIWGJUb3BuRHBfZUE1QnBYMVBENmVrcTZmT19qZw?oc=5

📷 Best Professional 3D Scanners 2026: Metrology & Blue Laser - https://3dprinting.com/
Best Professional 3D Scanners 2026: Metrology & Blue Laser https://3dprinting.com/
Reported by Google News - 3D Scanners on Dec 10, 2026.
Read more ? https://news.google.com/rss/articles/CBMib0FVX3lxTE9icFdrbVNRWFltblJqMXVUT2FfNUo4dDZBeHFGSGVULTUzNkk4Z2xkaTd3VXczeFFtTzdSSEtuSkJmc19DRnE1MjVGLTlCeDFzSlQ2cWxfeFpPY2c0TkNOMmVuOUZYVmswLWNYRWxPbw?oc=5

💻 Where Does Additive Manufacturing Fit into the Physical AI Investment Cycle?
Michael Petch at 3D Printing Industry wrote an article a couple of months back about Sifted Summit 2026, the London startup conference, and its focus on physical AI.
It’s well-worth reading, reported by 3DPrint.com on Dec 10, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/rmac-1440-1024722.webp
Read more ? https://3dprint.com/338328/where-does-am-fit-into-the-physical-ai-investment-cycle

🖨 REVIEW: SUNLU and INSLOGIC FilaDC i10 Keeps Ten Spools Print-Ready Without Heat
In this review we take a deeper look at the FilaDC i10, a ten-spool filament dehumidifying cabinet developed jointly by SUNLU and INSLOGIC.
The i10 provides a novel approach, rather than heating filament like a conventional dryer, the i10 circulates air inside a sealed cabinet through a molecular sieve desiccant that captures moisture at room […], reported by 3D Printing Industry on Dec 10, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/machine-scaled.jpg
Read more ? https://3dprintingindustry.com/news/review-sunlu-and-inslogic-filadc-i10-keeps-ten-spools-print-ready-without-heat-290204

🔥 Markforged's binder jetting business declared bankrupt
Nano Dimension CEO Moshe Rozenbaum described the bankruptcy proceedings as a 'difficult but necessary step.'
Reported by TCT Magazine on Dec 10, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/feature-4.png
Read more ? https://www.tctmagazine.com/markforgeds-binder-jetting-business-declared-bankrupt

🖨 Australia Boosts 3D Printing for Munitions With $10 Million Grant
Australia’s Queensland state government has given NIOA a $10 million (A$15 million) grant.
NIOA is an Aussie politician-friendly munitions firm that produces 155 mm artillery shells, and is maybe best, reported by 3DPrint.com on Dec 10, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/rhein2.jpeg
Read more ? https://3dprint.com/338092/australia-boosts-3d-printing-for-munitions-with-10-million-grant

🖨 Prusament PLA Ultraglow Orange LE 2026: A Glowing Birthday Edition to Celebrate Our 8th Anniversary
Celebrate Prusa's 8th anniversary with Prusament PLA Ultraglow Orange LE 2026 – a hyper-bright phosphorescent limited edition filament!
Reported by Prusa Blog on Dec 10, 2026.
Image ? https://assets.prusa3d.com/cdn-cgi/image/trim.left=0,trim.top=0,trim.width=1396,trim.height=650,width=698,height=325,fit=cover,quality=85,format=auto/https://storage.googleapis.com/prusa3d-content-prod-14e8-asset-manager-prod/b3f47475-2c9d-4bce-b0fc-f5b4221a8c6c.jpg
Read more ? https://blog.prusa3d.com/prusament-pla-ultraglow-orange-le-2026-a-glowing-birthday-edition-to-celebrate-our-8th-anniversary
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
