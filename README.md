# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #346 - 2026-12-19

🔥 Pentagon ban on 3D printers tied to China takes effect
As of today, December 18, 2026, the U.S.
Department of Defense can no longer enter into new contracts for additive manufacturing machines made by companies tied to China, reported by VoxelMatters on Dec 18, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Menacing-Printer-Army-Beneath-a-Red-Flag-150x150.jpg
Read more ? https://www.voxelmatters.com/pentagon-ban-on-3d-printers-tied-to-china-takes-effect

💻 Hyperion Systems and Edge Defence to build sovereign LFAM supply chain
Australian large format additive manufacturing company Hyperion Systems and New Zealand defense group Edge Defence have signed a memorandum of understanding to establish LFAM as a defense capability in New Zealand.
The agreement will start with a printed pilot hull for Edge’s Whāi uncrewed surface vessel (USV), reported by VoxelMatters on Dec 18, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/10/Hyperion-Timor-01-150x150.jpg
Read more ? https://www.voxelmatters.com/hyperion-systems-and-edge-defence-to-build-sovereign-lfam-supply-chain

🖨 Why the Prusa HT90 is our go-to system for tough materials
Less than two years ago, we reviewed the Prusa Pro HT90, the state-of-the-art, entry-level, industrial-grade system from Prusa Research.
It was not our first review (our review history goes all the way back to the MakerBot Replicator 2), but it marked the official start of the VoxelMatters Review Lab.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/prusa-ht90-feature-150x150.png
Read more ? https://www.voxelmatters.com/why-the-prusa-ht90-is-our-go-to-system-for-tough-materials

🖨 Ring-Shaped Laser Lets Metal 3D Printer Change Direction Without Turning the Wire Feeder
Researchers at University West and Cailabs have demonstrated a metal additive manufacturing (AM) setup that feeds wire through the center of a ring-shaped laser beam.
Complex parts require a printer to change direction continuously, and in wire-based systems those turns can affect how the material is deposited, reported by 3D Printing Industry on Dec 18, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Screenshot-2026-12-14-at-14.05.40-360x240.jpg
Read more ? https://3dprintingindustry.com/news/ring-shaped-laser-lets-metal-3d-printer-change-direction-without-turning-the-wire-feeder-290464

🖨 6K Additive’s Parent Company to Go Public in $550M Nasdaq Deal
One year after metal powder manufacturer 6K Additive went public in Australia, its parent company is preparing for its own stock market debut, this time in the U.S.
Massachusetts-based 6K, reported by 3DPrint.com on Dec 18, 2026.
Image ? https://3dprint.com/wp-content/uploads/2024/08/UniMelt-scaled.jpg
Read more ? https://3dprint.com/339059/6k-additives-parent-company-to-go-public-in-550m-nasdaq-deal

🖨 Xaar Inkjet Head Powers Flashforge CJ270 Full Color Desktop 3D Printer
UV flatbed printing is on the rise.
EufyMake‘s success has engendered a flood of flatbed printers that can print on mugs, t-shirts, and more, reported by 3DPrint.com on Dec 18, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/FlashForge-Sample-01-1024x683.jpg
Read more ? https://3dprint.com/338953/xaar-inkjet-head-powers-flashforge-cj270-full-color-desktop-3d-printer

🖨 AMPulse Asia: Metal 3D Printing Finds New Frontiers
Metal 3D printing is reaching new audiences at both ends of the market.
In the first half of December, China’s SnowX surpassed $10 million on Kickstarter for its desktop metal, reported by 3DPrint.com on Dec 18, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/09/IMAGE-1-SnowPod-product-image.jpg
Read more ? https://3dprint.com/339029/ampulse-asia-metal-3d-printing-finds-new-frontiers

🖨 Melt3D is Making Nonplanar 3D Printing Probable
Planar 3D printing has always been seen as the next best thing, but it has never actually become the next best thing.
3D printer architectures and slicing software would need, reported by 3DPrint.com on Dec 17, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/nonplanar-819x1024.webp
Read more ? https://3dprint.com/338677/melt3d-is-making-nonplanar-3d-printing-probable
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
