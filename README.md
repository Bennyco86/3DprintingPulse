# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #358 - 2026-12-31

🔥 Firestorm Labs 3D Prints and Flies Two Unfamiliar Drones at Edwards Air Force Base
Drone manufacturer Firestorm Labs has 3D printed, assembled and flown two aircraft it had never built before, using design files supplied without notice by the U.S.
The company produced the fixed-wing drone and quadcopter with xCell, its deployable manufacturing system, during a one-week event at Edwards Air Force Base in California, reported by 3D Printing Industry on Dec 30, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/1798018756260-360x240.jpeg
Read more ? https://3dprintingindustry.com/news/firestorm-labs-3d-prints-and-flies-two-unfamiliar-drones-at-edwards-air-force-base-290804

🚨 For the Love of God Please Start a Print Farm
Please, please just start a print farm.
Just pretty please, reported by 3DPrint.com on Dec 30, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/2-print-farm-rows-printers-1024x683.webp
Read more ? https://3dprint.com/339518/for-the-love-of-god-please-start-a-print-farm

📷 Revopoint MIRACO 2 Kickstarter Ends January 8: Tester Scans and a Closer Look at Revo Agents - https://3dprinting.com/
Revopoint MIRACO 2 Kickstarter Ends January 8: Tester Scans and a Closer Look at Revo Agents https://3dprinting.com/
Reported by Google News - 3D Scanners on Dec 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMiekFVX3lxTE9YQi16U1dxT3BjQ3oxbF8tUzJhVlhmZFFJbGFPbm9lcmpUSktHVTVRYlZtd3ZKWFd1bS1BSXRPdERjZzRJQjYxZzhDTzNjZWZQSVJMeEpSUko0WndrZkZ0T0dMUWZZcGhvcXl4U0lsMzdzdHowVkRRSEF3?oc=5

📷 From 3D Scan to Factory Fit in a Day: Custom Dash Speaker Mounts for a Volkswagen Van - All3DP
From 3D Scan to Factory Fit in a Day: Custom Dash Speaker Mounts for a Volkswagen Van All3DP
Reported by Google News - 3D Printing on Dec 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMiqgFBVV95cUxOU0NacUxNbVhnd1gxelVZZ2ZXbjJfUl8tVUdLOTByb2hzcFl3cXFWNEsycU5nTDUxV3hQdGxlMWNSTzQ3SHRKVXpTQmJPTEpvMWp5SXZXbWRvM21EV0hQMkRobjZjOWtGdDhyWmRLMDgwc0xRdnR6S2huU3oyMkVacnBjRW1lbl9lOWdPU18zdXAwOTJMU01PbzVEaFVLU0tCdUhfZ1RkN2xhZw?oc=5

💻 AIRION Reworks U-2 Pilot Relief System in Two Weeks with 3D Printing
AIRION has used 3D printing to adapt an in-flight bladder relief system for U-2 pilots, returning a revised version to Beale Air Force Base, California, about two weeks after an initial two-day evaluation.
Female pilots at the base are now assessing the equipment, reported by 3D Printing Industry on Dec 30, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/260715-F-IE966-1525-360x240.jpg
Read more ? https://3dprintingindustry.com/news/airion-reworks-u-2-pilot-relief-system-in-two-weeks-with-3d-printing-290772

🖨 3D Printing Industry review of the year: September 2026
In September 2026, Japanese electronics group TDK agreed to buy metal 3D printing company Fabric8Labs for up to $400 million in cash.
TDK’s venture arm had backed the San Diego company at the seed stage, reported by 3D Printing Industry on Dec 30, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/11/maxresdefault-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-september-2026-290908

🖨 3D Printing Industry review of the year: August 2026
On 19 August 2026, 3D Printing Industry reported that Hadrian had raised $1.37 billion in Series D equity at a valuation of $7.87 billion.
Earlier in the month, Hadrian Automation had appeared alongside 24 other teams selected for a $10.5 million programme to qualify suppliers of metal 3D printed parts, reported by 3D Printing Industry on Dec 30, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/08/1786736372523.jpeg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-august-2026-290795

🖨 ThinkMetal secures $723,000 to advance metal 3D printing
Indian metal additive manufacturing company ThinkMetal has secured INR 67 million (US$723,000) in financing from India’s Technology Development Board (TDB), part of the Department of Science and Technology (DST), to...
Announced on December 8, the agreement covers approximately half of the INR 134.1 million (US$1.45 […], reported by 3D Printing Industry on Dec 30, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/ThinkMetal-360x240.jpg
Read more ? https://3dprintingindustry.com/news/thinkmetal-secures-723000-to-advance-metal-3d-printing-290865
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
