# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #326 - 2026-11-29

💻 Fixing a Turbine Blade Instead of Replacing It: Fives AddUp and ADAXIS Show DED Repair
Fives AddUp and French software developer ADAXIS have formed a strategic partnership that makes ADAXIS’ AdaOne software compatible with AddUp’s BeAM 400 and BeAM 800 laser powder directed energy deposition (DED-LB/P)...
Users of either machine can now prepare jobs, generate complex multi-axis toolpaths, simulate machine motion and create programs within AdaOne, reported by 3D Printing Industry on Nov 28, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/AddUp_BeAM-400-BeAM-800-2048x682-1-150x100.jpg
Read more ? https://3dprintingindustry.com/news/fixing-a-turbine-blade-instead-of-replacing-it-fives-addup-and-adaxis-show-ded-repair-257531

💻 Sinto Exits 3DCERAM as Employees Take Over Ceramic AM Firm in Management Buyout
Four employees of 3DCERAM, the ceramic additive manufacturing (AM) company based in Bonnac-la-Côte, France, have proposed buying the business through a management buyout.
Its current shareholders back the plan: the Sintokogio Group (Sinto) and founders Christophe Chaput and Richard Gaignon, reported by 3D Printing Industry on Nov 28, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/1795598814023-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/sinto-exits-3dceram-as-employees-take-over-ceramic-am-firm-in-management-buyout-257460

🚀 Paanduv adds part-scale analysis and WAAM simulation to AM PravaH v3.0
Indian engineering simulation software developer Paanduv Applications has released AM PravaH v3.0, introducing part-scale thermo-mechanical analysis, Wire Arc Additive Manufacturing (WAAM) simulation, and new...
Named “Enchanting Eagle,” the latest version expands the software’s existing melt-pool dynamics and microstructure simulation capabilities to include predictions of thermal and mechanical behavior…, reported by 3D Printing Industry on Nov 28, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/image-150x100.jpeg
Read more ? https://3dprintingindustry.com/news/paanduv-adds-part-scale-analysis-and-waam-simulation-to-am-pravah-v3-0-257497

📰 MIT’s 3D Printed Materials Keep Damage 37% More Spread Out, Mitigating Collapse
Researchers at MIT and Northeastern University have created a new class of 3D printed “scale-rich metamaterials” that replace a repeating unit cell with a disordered network of beams in many sizes.
In compression and drop-weight tests, the polymer samples absorbed impacts and resisted crushing better than conventional lattice and honeycomb metamaterials, reported by 3D Printing Industry on Nov 28, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/MIT-MultiMeta-01-Press_0-150x100.jpg
Read more ? https://3dprintingindustry.com/news/mits-3d-printed-materials-keep-damage-37-more-spread-out-mitigating-collapse-257507

🚀 JEOL Launches Electron Beam Metal 3D Printer for Tungsten 3D Printing: Technical Specifications and Pricing
launched the JAM-5200EBMPlus, an electron beam metal 3D printer.
The system offers four build units for different metals and build scales and introduces a scanning mode called Multi-Dot Scanning, reported by 3D Printing Industry on Nov 28, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/img_jam5200ebm_main_20260212-150x100.jpg
Read more ? https://3dprintingindustry.com/news/jeol-launches-electron-beam-metal-3d-printer-for-tungsten-3d-printing-technical-specifications-and-pricing-257439

🖨 4 tricks that 3D printer manufacturers never tell you about - How-To Geek
4 tricks that 3D printer manufacturers never tell you about How-To Geek
Reported by Google News - 3D Printing on Nov 28, 2026.
Read more ? https://news.google.com/rss/articles/CBMihgFBVV95cUxOWEdyNjk5X0E4WEhBd3dyZlhBWHQ1cjhYYXdMcWR2RE9CckdGdnMwdHlnalJmanpyMHdpVUlJLXVqZldfWEtEbjZLcEtqSDQ2dE9VX3NvT0U3TmM3LWNMd2d5dFFab3RYd013UHpHamNjN2l5ajlDQ2ZQN2FPNmRzb0d3RmpEZw?oc=5

🖨 What Is ENAVISION? Ermaksan Additive’s 3D Printer - Envanter Medya
What Is ENAVISION?
Ermaksan Additive’s 3D Printer Envanter Medya, reported by Google News - 3D Printing on Nov 28, 2026.
Read more ? https://news.google.com/rss/articles/CBMia0FVX3lxTE00QVhRdkhxSG1EY1NfNXlKWlF0QUVrM3dRVDd1SGc5V1dZWGpKWFBfczVsUVJmMW1UVTVtSHpKUEh2ODN5azhGVGFGV09wZlRQczh3LTRIa0xyZldRTTNTb1hUa0tMU3hHLWhZ?oc=5

🖨 Micro Center Still Has Actual Black Friday Deals on 3D Printers, Desktops and SSDs - CNET
Micro Center Still Has Actual Black Friday Deals on 3D Printers, Desktops and SSDs CNET
Reported by Google News - 3D Printing on Nov 28, 2026.
Read more ? https://news.google.com/rss/articles/CBMicEFVX3lxTE1QTkl6cGhpV2hZSWpRbE51OGhDMGNZVkV5R2l1dEVFdmFpY0NSeVlYbWg0Wkk1VENYd3ZYekYzd1ZCS05XWXBKTDB1TVJkS1B6ZUkzbVFuejg1d1hZQjQ5blNlSThnWlE2NThhVUhzdUo?oc=5
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
