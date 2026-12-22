# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #349 - 2026-12-22

📷 VoxelMatters Reviews: Revopoint MetroY Ultra, metrology for the rest of us
The MetroY Ultra is Revopoint‘s most measurement-focused 3D scanner so far.
It’s a wireless handheld and desktop device that puts multi-line blue laser scanning and full-field structured light in a single 450 g body, reported by VoxelMatters on Dec 21, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/metro-Y-ultra-revopoint-3D-scanner-review-150x150.jpg
Read more ? https://www.voxelmatters.com/voxelmatters-reviews-revopoint-metroy-ultra-metrology-for-the-rest-of-us

📷 Ecoglow Invests in New Robot and 3D Scanner Businesses... A "Two-Track" Push to Resume Trading and Improve Earnings - 아시아경제
Ecoglow Invests in New Robot and 3D Scanner Businesses...
A "Two-Track" Push to Resume Trading and Improve Earnings 아시아경제, reported by Google News - 3D Scanners on Dec 21, 2026.
Read more ? https://news.google.com/rss/articles/CBMiZEFVX3lxTFBCdy1RUFkxWFpTS0tIM2ZFR3RfaEh2WE9ESzlwZVA3cXdoRGIwMm1mWGhxVldTX2FCRGZXMllETGs0TW5JX2l3QkFsdW42akNDWGptQlNMWmMyUkZxM2p6MnctUjE?oc=5

💻 Through Everything (999): hingeless 3D printed eyewear
Sweet’n Savoury, a design studio based in Maribor, Slovenia, has created a pair of hingeless performance sunglasses.
The eyewear frames, called Through Everything (999), are made as a single piece using desktop FFF 3D printing and glass-fiber-reinforced nylon (PA6-GF), reported by VoxelMatters on Dec 21, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/sns-sunglasses-2-150x150.jpeg
Read more ? https://www.voxelmatters.com/through-everything-999-hingeless-3d-printed-eyewear

🖨 AM's Defining Moments #21: Bambu Lab changes the game
Chinese desktop machines dominate sales.
Reported by TCT Magazine on Dec 21, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/AM---s-Defining-Moments--11--1.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-21-bambu-lab-changes-the-game

🖨 Two-metre Nikon SLM Solutions NXG system being developed for DOW may be made more widely available
Nikon Advanced Manufacturing is developing multiple two-metre Z-height Nikon SLM Solutions laser powder bed fusion systems to support the production of Tomahawk Land Attack Missile (TLAM) mid-bodies.
Reported by TCT Magazine on Dec 21, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/7-questions-wp-lp.png
Read more ? https://www.tctmagazine.com/two-metre-nikon-slm-solutions-nxg-system-being-developed-for-dow-may-be-made-more-widely-available

💻 AM's Defining Moments: Wildcard Choice - LEGO’s first 3D-printed retail element
As chosen by Oliver Johnson, Editor, Med-Tech Insights
Reported by TCT Magazine on Dec 21, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/AM---s-Defining-Moments--13--1.png
Read more ? https://www.tctmagazine.com/ams-defining-moments-wildcard-choice-legos-first-3d-printed-retail-element

💻 Lincsolution and Hanwha Ocean to 3D Print Discontinued Parts for Naval Ships and Submarines
South Korean 3D printing company Lincsolution and shipbuilder Hanwha Ocean have agreed to work together on applying additive manufacturing (AM) to the maintenance, repair, and overhaul (MRO) of naval ships and...
The memorandum of understanding (MOU) was signed on December 11 and announced on December 15, reported by 3D Printing Industry on Dec 21, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/naval-parts-360x240.jpg
Read more ? https://3dprintingindustry.com/news/lincsolution-and-hanwha-ocean-to-3d-print-discontinued-parts-for-naval-ships-and-submarines-290491

💻 University West and Cailabs demonstrate direction-independent wire DED
Researchers at University West in Trollhättan, Sweden, in collaboration with beam-shaping specialist Cailabs, have demonstrated a wire-fed laser directed energy deposition process in which deposition behaves...
Using Cailabs’ patent-pending CANUNDA-DED optic, the team fed wire through the center of the laser beam and built a closed square wall with comparable … The post University West and Cailabs demonstrate, reported by VoxelMatters on Dec 21, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Laser-beam-directional-02-150x150.jpg
Read more ? https://www.voxelmatters.com/university-west-and-cailabs-demonstrate-direction-independent-wire-ded
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
