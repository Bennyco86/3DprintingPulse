# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #345 - 2026-12-18

🔥 Fusion reactor copper heat sinks depowdered in
As copper LPBF advances through innovations in material, lasers, and process strategies, certain challenges have continued to hinder the process.
Challenges like depowdering printed parts, particularly those with complex internal channels, reported by VoxelMatters on Dec 17, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/solukon-4-150x150.jpeg
Read more ? https://www.voxelmatters.com/two-fusion-reactor-copper-heat-sinks-depowdered-in-under-7-hours-using-solukon-tech

📷 3D Systems Korea - [New] Faro Focus 3D Scanner - 다아라
3D Systems Korea - [New] Faro Focus 3D Scanner 다아라
Reported by Google News - 3D Scanners on Dec 16, 2026.
Read more ? https://news.google.com/rss/articles/CBMiaEFVX3lxTE5Qek9kVDZhZWo1eENvNnRvWDFWWnlHRm9VdDZqQUw4UVhzUmkzVXFwS1JCdVo5MVVyRmg1SmZJMEozQWZHMGlBTUhIa2pJQ1ZxczR5U3B1U2RvMzh6REdjUHJmMzZHWFZK?oc=5

💻 3D printed airless tires win Popular Science award
Ukrainian developer Print&Live UA and large-format additive manufacturing specialist iSCALE3D have won a 2026 Popular Science Best of What’s New Award for their 3D printed airless tires designed for unmanned ground...
Published on December 9, Popular Science’s annual awards recognized 60 innovations across 12 categories, with the tires selected in the Emergency Services […], reported by 3D Printing Industry on Dec 17, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/airless-reifen-studio-iscale3d-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printed-airless-tires-win-popular-science-award-290458

♻️ AEIP introduces U.S.-Patented VTPM pellet 3D printing technology - 3d adept
AEIP introduces U.S.-Patented VTPM pellet 3D printing technology 3d adept
Reported by Google News - 3D Printing on Dec 17, 2026.
Read more ? https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBPRHZpYW0yUGoyZ1ZsaUQ5VkJDYmw0Ry13WWhwWnkxREw3ejhHVjVKUTlSZk15cXhyQkx5LVo2UnA4UE00V2JaODl1anVKN2NyMWpkQlo5NzhiZ2ljMnUyMHVVem5YLUk?oc=5

🖨 Parallax invests in two Velo3D Sapphire XC metal 3D printers to support gas turbine production
Parallax is developing gas turbines designed for on-site power generation to address the growing energy demands of artificial intelligence (AI) data centres.
Reported by TCT Magazine on Dec 17, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/Sapphire-XC-Hero-HR-TX-clean-e1712400438300--1-.png
Read more ? https://www.tctmagazine.com/parallax-invests-in-two-velo3d-sapphire-xc-metal-3d-printers-to-support-gas-turbine-production

🖨 Velo3D customer Atomic Industries secures up to $1.125 billion Pentagon loan
Atomic Industries, a Detroit-area tool and die manufacturer that uses Velo3D metal AM to produce tooling inserts, has received a conditional commitment for a loan of up to $1.125 billion from the US Department of...
The commitment, made on December 16, 2026, is intended to finance a large-scale US … The post Velo3D customer Atomic Industries secures up to $1.125 billion Pentagon loan appeared first on VoxelMatters - The heart of...
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Atomic_Industries_1763501140914-150x150.jpg
Read more ? https://www.voxelmatters.com/velo3d-customer-atomic-industries-secures-up-to-1-125-billion-pentagon-loan-for-us-tooling-plant

🖨 Amaero announces Russell 3000 and Russell 2000 inclusion
US metal powder manufacturer Amaero Inc.
(Nasdaq: AMRO, ASX: 3DA) has been added to the Russell 3000 index following FTSE Russell’s December 2026 reconstitution, effective December 14, reported by 3D Printing Industry on Dec 17, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2025/05/Refractory-Powders.jpg
Read more ? https://3dprintingindustry.com/news/amaero-announces-russell-3000-and-russell-2000-inclusion-290456

🖨 Repentium completes RX150 multi-resolution FFF system for series production
Salzburg-based deep-tech startup Repentium has completed the RX150, its first industrial FFF 3D printer designed for series production, after seven years of development.
The machine moves the company beyond its pilot system and brings its multi-resolution process to manufacturers producing large, dimensionally accurate parts in high-performance polymers such as PEEK, PEKK, and PEI, reported by VoxelMatters on Dec 16, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Repentium_rx150_front-150x150.jpg
Read more ? https://www.voxelmatters.com/repentium-completes-rx150-multi-resolution-fff-system-for-series-production
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
