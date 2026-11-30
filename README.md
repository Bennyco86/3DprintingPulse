# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #327 - 2026-11-30

🔥 Albany man convicted of 3D printing "an arsenal" to be sentenced Monday - WRGB
Albany man convicted of 3D printing "an arsenal" to be sentenced Monday WRGB
Reported by Google News - 3D Printing on Nov 30, 2026.
Read more ? https://news.google.com/rss/articles/CBMisAFBVV95cUxPWWNPaGp5am11VWpMSVRWYkQ5UkNWbWNTVlFlU1dGZ293andlamptb3B0WjFWYjcwR1UxWkJvZGlZSGN2enN5T1NIWXBKOTVpRkVmTllqMnZxM3hOOEVTbmphN2tsMHEySG9fN3JOWmRtVE1VVjNHUi1kX0I0d2lqU0VzaVBPSFN2RTVoNmdaVDVtT1ZhaDlydEFTeFk0UWZHWVpITzc1TzV0eGJSd3lnNQ?oc=5

📷 Geely Uses 3D Scanning to Measure Crash Deformation and Support Simulation Checks
Automaker Geely is using the FreeScan Trak Pro Series, an optical tracking 3D scanning system from SHINING 3D Metrology, to analyze how vehicle bodies deform in crash tests.
The system is installed in the Precision Measurement Test Lab at the Geely Safety Centre, the automaker’s facility for automotive safety testing, reported by 3D Printing Industry on Nov 29, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/Engineer-using-SHINING-3D-Metrology-FreeScan-Trak-Pro-Series-to-scan-a-vehicle-in-Geelys-Precision-Measurement-Test-Lab-150x100.jpg
Read more ? https://3dprintingindustry.com/news/geely-uses-3d-scanning-to-measure-crash-deformation-and-support-simulation-checks-257375

💻 Titanium 3D printing adopter Stark Future becomes Europe’s first electric motorcycle unicorn
Stark Future became the first electric motorcycle company in Europe to reach unicorn status after closing an equity round of more than €150 million at a €1.2 billion pre-money valuation.
The Barcelona-based company is known for its VARG electric motocross, enduro, and supermoto bikes and for its push to bring titanium 3D printing into series production … The post Titanium 3D printing adopter Stark, reported by VoxelMatters on Nov 29, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2024/11/Stark-Future-150x150.jpg
Read more ? https://www.voxelmatters.com/titanium-3d-printing-adopter-stark-future-becomes-europes-first-electric-motorcycle-unicorn

🚀 Tekna signs long-term powder supply agreement with Safran
Tekna has signed a long-term agreement to supply Ti-6Al-4V titanium alloy and AlSi7Mg aluminum alloy powders to Safran, the aviation, defense and space group.
The agreement with the Canadian metal powder and plasma systems maker covers Safran’s additive manufacturing operations and includes a forecasting protocol that gives Tekna advance sight of demand, so it can … The, reported by VoxelMatters on Nov 29, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2023/05/product-tekna__titanium-150x150.jpg
Read more ? https://www.voxelmatters.com/tekna-signs-long-term-powder-supply-agreement-with-safran

🚀 SIMA San Diego using 3D printing to become self sufficient
Shore Intermediate Maintenance Activity (SIMA) San Diego is using additive manufacturing to recreate ship parts that are no longer available through U.S.
Navy ordering systems, reported by VoxelMatters on Nov 29, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/11/SIMA-San-Diego-01-150x150.jpg
Read more ? https://www.voxelmatters.com/sima-san-diego-using-3d-printing-to-become-self-sufficient

🚀 TNB Remaco Reverse Engineers and 3D Prints Impeller with Meltio as Alternative to Two-Month Conventional Route
TNB Remaco, which supports power generation and oil and gas plants, has reverse engineered and 3D printed an open impeller for pumps and compressors using wire-laser metal deposition from Spanish manufacturer Meltio.
The roughly 11 kg part was deposited in SS316L stainless steel and CNC machined to its final geometry, reported by 3D Printing Industry on Nov 29, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/tnb_remaco_training-150x100.jpg
Read more ? https://3dprintingindustry.com/news/tnb-remaco-reverse-engineers-and-3d-prints-impeller-with-meltio-as-alternative-to-two-month-conventional-route-257392

🚀 Pratt & Whitney Develops Valox Drone and Munitions Engines Using 3D Printing That Can Make Parts in Under a Week
RTX business Pratt & Whitney is developing Valox, a family of lightweight engines for small munitions and uncrewed aircraft, using metal additive manufacturing (AM) and a suite of digital engineering tools.
According to the company, the engines will produce 500 to 1,800 pounds of thrust, fit a variety of airframes, and go from a clean-sheet…, reported by 3D Printing Industry on Nov 29, 2026.
Image ? https://3dprintingindustry.com/wp-content/uploads/2026/11/Valox_1920x1080-150x100.jpg
Read more ? https://3dprintingindustry.com/news/pratt-whitney-develops-valox-drone-and-munitions-engines-using-3d-printing-that-can-make-parts-in-under-a-week-257386

📰 Quantum Systems set battery-electric drone speed record
Quantum Systems has set a world speed record for the fastest battery-electric flying object with its Apex Recordhunter drone, reaching an official two-way 100-meter speed of 727 km/h.
The flight took place on a military base in Germany, and the Munich-based company confirmed that independent experts verified the result on site by evaluating GPS speed … The post Quantum Systems set battery-electric, reported by VoxelMatters on Nov 28, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/11/Quantum-Systems-drone-01-150x150.jpg
Read more ? https://www.voxelmatters.com/quantum-systems-set-battery-electric-drone-speed-record
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
