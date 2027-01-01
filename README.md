# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #359 - 2027-01-01

🖨 This Super Fast Pen Plotter Has a Tool Changer - Hackster.io
This Super Fast Pen Plotter Has a Tool Changer Hackster.io
Reported by Google News - 3D Printing on Dec 31, 2026.
Read more ? https://news.google.com/rss/articles/CBMikgFBVV95cUxNVXNJdGwwQS1CN2RoMjlTOURBeEIxbkhsdl9uVHoxNXJOaEpxTG50bEZrclZSZEFkUjdsUEFxQjVIYURTdldOcEY3ZFdDX1dJZDJ6VHJ1MG4xWDJSd1AzVzBhZU8zLVJlMF9YRkJuZC1TellaRHYtMHFnVGtEYmcxX1hvT2JxOWtiLVBkajNrOEUyQQ?oc=5

📷 Goldwind blade supplier using SHINING 3D scanners to inspect wind turbine blades
Blade manufacturer Chengfei WindPower Equipment is using SHINING 3D metrology scanners to inspect wind turbine blades produced for Goldwind, checking geometry at the mold, assembly and final inspection stages.
SHINING 3D said that Goldwind had ranked first globally in newly installed wind turbine capacity for four consecutive years, reported by VoxelMatters on Dec 31, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/SHINING-3D-wind-turbines-09-150x150.jpg
Read more ? https://www.voxelmatters.com/goldwind-blade-supplier-using-shining-3d-scanners-to-inspect-wind-turbine-blades

💻 2026: A year of 3D printing in sports
The sports sector has been a particularly productive adopter of AM technology in recent years.
The pairing makes sense: there is a need for high-performance equipment and products in sports, which 3D printing can enable through innovative design, reported by VoxelMatters on Dec 31, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/07/bd-bbc-trails-bts-still009-150x150.jpg
Read more ? https://www.voxelmatters.com/2026-a-year-of-3d-printing-in-sports

🖨 3D Printing Industry review of the year: October 2026
Farsoon Technologies planned to keep 480 of the 520 standard metal 3D printers it expected to build in the first year at its proposed new factory.
As 3D Printing Industry reported in October 2026, the Chinese manufacturer wanted to use them to make parts for other companies.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/A-heatsink-made-using-Farsoon-metal-3D-printing.-Photo-by-Michael-Petch-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-october-2026-290910

💻 U.S. Navy 3D Prints Copper-Nickel Fittings Within 48 Hours for USS Gerald R. Ford Repair
Navy has used additive manufacturing (AM) to produce 18 copper-nickel (CuNi) fittings for repairs to the chilled water piping system on the aircraft carrier USS Gerald R.
Ford (CVN 78), reported by 3D Printing Industry on Dec 31, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/1000w_q95-1-360x240.jpg
Read more ? https://3dprintingindustry.com/news/u-s-navy-3d-prints-copper-nickel-fittings-within-48-hours-for-uss-gerald-r-ford-repair-290787

💻 BikePrint3D turns 3D printing into a bicycle maintenance tool
Italian studio BikePrint3D designs tools and accessories for bicycle maintenance that are made using 3D printing.
Its best-known product is the Stem Holder, a support that keeps the stem and handlebars in a stable position while working on a bicycle, reported by VoxelMatters on Dec 31, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/1000116590-scaled.jpg-150x150.webp
Read more ? https://www.voxelmatters.com/bikeprint3d-turns-3d-printing-into-a-bicycle-maintenance-tool

🖨 “3D Printing Is Not a Crime”: David Tobin on Why the Industry Needs a Say in Gun Legislation
When David Tobin learned that California lawmakers were about to hold a hearing on a bill to regulate 3D printers, he got in his car and drove about 600 kilometers to the state capital, Sacramento.
“I have no political connections,…, reported by 3D Natives on Dec 30, 2026.
Image ? https://www.3dnatives.com/en/wp-content/uploads/sites/2/2026/12/startup-of-the-year-1.jpg
Read more ? https://www.3dnatives.com/en/3d-printing-industry-gun-legislation-31122026

🚀 3D printing resellers: the 2026 3DPI Awards shortlist
This year’s Value-added Reseller of the Year shortlist shows that a 3D printer purchase now involves much more than hardware.
The ten finalists, 3DCRIAR, 3DGBIRE, AdvancedTek, GoEngineer, Mark3D, MatterHackers, Nota3D, Phillips Corporation, TriMech Group and Vision Miner, range from a regional Stratasys service partner in the US Midwest to, reported by 3D Printing Industry on Dec 31, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/11/2026-3DPI-Awards-Vote-Now-360x240.png
Read more ? https://3dprintingindustry.com/news/3d-printing-resellers-the-2026-3dpi-awards-shortlist-290923
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
