# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #360 - 2027-01-02

💻 'Every minute it takes to do maintenance counts towards saving someone's life': The US Navy reveals why it is pushing 3D printing in a big way in 2027 - TechRadar
'Every minute it takes to do maintenance counts towards saving someone's life': The US Navy reveals why it is pushing 3D printing in a big way in 2027 TechRadar
Reported by Google News - 3D Printing on Jan 01, 2027.
Read more ? https://news.google.com/rss/articles/CBMihwJBVV95cUxQMjF0SllUcUFoZ0ZNb3JFaWsweTRiZWRzdldOeElUeVlvUFhWRjRGazNla2JXT195MGE0SjhQS2RVcTJvdFJTSjJiZi1wZEpzSkVOUGpzOXJlem9VbS11NVMxS183RVFRY013NmJBcDRxdHg0enJ5VXJuTWk2WkVJcVlUWUdUR05uOVFVZlBoYkpLNGJSS3NXZEU5VHBPSHlHSWJqNGk1Q0gzT0dZRG5vQk9jY19BZmxRY1FaWUppYXZQSGlmVXY2aWVzSzVodnR0T1ItUXlUREpUZ2xuaHlBeE5jN3FIQnlzeVQ5OUJzSU1zSm5ZaVc4eFk0TkxyN3lYSHVVSFpqNA?oc=5

🖨 3D Printing Industry review of the year: November 2026
VulcanForms already ran 35 EOS M4 ONYX metal printers in Devens, Massachusetts, when it ordered another 200, together with ancillary equipment.
Announced on 17 November, it was the largest single order in EOS’s history, according to the German manufacturer, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/The-view-from-the-Palace-of-Westminster.-Photo-by-Michael-Petch-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-november-2026-290913

🚀 Titomic to Supply 20 More Cold Spray Systems for Repairs in Ukraine
Australia-based provider of technology solutions for industrial-scale metal additive manufacturing Titomic will send another 20 cold spray systems to Ukraine in 2027 under a $2.2 million (AUD 3.35 million) order,...
Its Dutch subsidiary, Titomic Europe, received the contract from a major U.S, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/T-Blog-Post-Image-TKF523-Rugged-360x240.jpg
Read more ? https://3dprintingindustry.com/news/titomic-to-supply-20-more-cold-spray-systems-for-repairs-in-ukraine-290700

🚀 Northwestern Engineers 3D Print Self-Sensing Artificial Muscles in One Step
Northwestern University engineers have developed a 3D printing method for artificial muscles that produces the soft shell and liquid electrode of each fiber in a single extrusion step.
The study was published in the journal Device on December 15, 2026, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Screenshot-2026-12-24-at-12.02.56-360x240.jpg
Read more ? https://3dprintingindustry.com/news/northwestern-engineers-3d-print-self-sensing-artificial-muscles-in-one-step-290758

🚀 Anthropic Launches Claude 3D Builds to Turn Text Prompts into 3D Printable Models
AI research company Anthropic launched Claude 3D Builds, a beta tool that turns a written description, photo, sketch or CAD file into a 3D model ready for printing.
It is open to subscribers on the company’s Claude Pro, Max and Ultra plans, and no CAD experience is required, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/5f8e43799282d455ccef48b076d757967e30734d-360x240.jpg
Read more ? https://3dprintingindustry.com/news/anthropic-launches-claude-3d-builds-to-turn-text-prompts-into-3d-printable-models-290761

🦺 RIT researchers map hydrogel performance to pave the way for 3D bioprinted skin, prosthetics and organs
Researchers at the Rochester Institute of Technology (RIT) are testing how different hydrogel-based materials behave in 3D bioprinting.
They want to build a reference dataset that future work on printed skin grafts, prosthetics and eventually human organ tissue can draw on, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/1795552414712-360x240.jpeg
Read more ? https://3dprintingindustry.com/news/rit-researchers-map-bioink-performance-to-pave-the-way-for-3d-bioprinted-skin-prosthetics-and-organs-290522

🚀 LONGER ePrint Desktop UV Printer Launched: Technical Specifications and Pricing
Chinese manufacturer LONGER is targeting small businesses and independent creators with the ePrint, a desktop UV printer series that starts at $1,899 in its U.S.
That is $600 below the regular price of $2,499 and buys the entry-level Single UV version, also called the ePrint SE, reported by 3D Printing Industry on Jan 01, 2027.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/20261221220108EST_image_1-360x240.jpg
Read more ? https://3dprintingindustry.com/news/longer-eprint-desktop-uv-printer-launched-technical-specifications-and-pricing-290808

📰 Texas A&M Turns Nickel Loss into a Tool for 3D Printing Nitinol
Texas A&M University researchers have 3D printed a single nitinol part that moves in stages, with each section responding at its own temperature.
The team believes it is the first demonstration of stepwise actuation in a single graded nitinol part, reported by 3D Printing Industry on Dec 31, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/1-s2.0-S2214860426002022-ga1_lrg-360x240.jpg
Read more ? https://3dprintingindustry.com/news/texas-am-turns-nickel-loss-into-a-tool-for-3d-printing-nitinol-290779
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
