# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #350 - 2026-12-23

🔥 Senator Cotton urges DOE to ban Chinese-made 3D printers as Pentagon AM restrictions take effect
Senator Tom Cotton (R-Arkansas) has asked Energy Secretary Chris Wright to ban Chinese-made 3D printers from Department of Energy (DOE) facilities, including the national laboratories that maintain the U.S.
nuclear weapons stockpile, reported by 3D Printing Industry on Dec 22, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2025/07/The-Pentagon.-Photo-via-the-United-States-Department-of-Defense.png
Read more ? https://3dprintingindustry.com/news/senator-cotton-urges-doe-to-ban-chinese-made-3d-printers-as-pentagon-am-restrictions-take-effect-290520

📷 FABVIA M1 PRO, a Setup-Free UV Laser Engraver with Built-in 3D Scanner - All3DP
FABVIA M1 PRO, a Setup-Free UV Laser Engraver with Built-in 3D Scanner All3DP
Reported by Google News - 3D Scanners on Dec 22, 2026.
Read more ? https://news.google.com/rss/articles/CBMilgFBVV95cUxQaUQ2MHU2UmJVZWdLMVB0VC1vdnlvRFdhNWJHZzlRWHN3dDI5Z2FXeE1hWWJlN2hfMWFzVlRlTkVQd29qem9aUzNTWU1zRG9qY0ZvRDdqS1NxdmhBVkQtX09YQnRLZ1gxNnRmb05WZHdnRjkxOEZXaWdCOFRwdS1ySldhT2FrYl9RVGdyYmM2R05Xb1I3ekE?oc=5

📷 New EUR 1.5 mil 3D scanner at Podgorica Airport still awaiting regulatory approval, further testing required - CdM
New EUR 1.5 mil 3D scanner at Podgorica Airport still awaiting regulatory approval, further testing required CdM
Reported by Google News - 3D Scanners on Dec 22, 2026.
Read more ? https://news.google.com/rss/articles/CBMi0AFBVV95cUxQYktNc1dVVzVRWDZDYkdZdy0xRGR3Mm5GUS1xel9IWm5DdWtTRnc2dE5BWG5HZFR6RXkyWURBd3ZESDNlVkJfVE1BSEFobnU1dXpBZWRqVXd2WjlUN2xMenpEY0NWaWh2SzJ2cE00ZFppZnRGRWxSU0E1SkVaRGlTa2Fac2hZLXk1d09ZVFpRWUlnRWcxNm1hTXV2cE5qRW9IMEdrd2JHS0xpNkl1dDdCQmxpOXh3T2RUZGxsTXJISk1tQTUzNzlLS0k5WUFSaU52?oc=5

💻 DISCMAM project validates on-site repair & spare parts approach for European defence sector
Earlier this month, the partners gathered at Fieldmade's facilities in Oslo, Norway, to present their results and perform a live demonstration of their end-to-end digital approach to component repair and spare parts...
Reported by TCT Magazine on Dec 22, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/DISCMAM-Project-Final-Meeting-2048x1536.png
Read more ? https://www.tctmagazine.com/discmam-project-validates-on-site-repair-spare-parts-approach-for-european-defence-sector

🖨 ASTRO America awarded contract to support US Army adoption of large-scale additive manufacturing
The project marks the culmination of several years of work by both ASTRO and the Army to develop and deliver large-scale metal additive manufacturing technology for key military applications.
Reported by TCT Magazine on Dec 22, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/ASTRO-1.png
Read more ? https://www.tctmagazine.com/astro-america-awarded-contract-to-support-us-army-adoption-of-large-scale-additive-manufacturing

🖨 3D Printing Industry review of the year: February 2026
Nikon’s near-¥90 billion impairment charge, mostly against its additive manufacturing business, put the financial assumptions behind industrial metal printing under scrutiny in February.
Revised cash-flow expectations no longer supported the carrying values of goodwill and intangible assets following its acquisition of SLM Solutions, reported by 3D Printing Industry on Dec 22, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Nikon-SLM-Solutions-launch-the-Mach-X-at-Formnext-2026.-Photo-by-Michael-Petch-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-february-2026-290548

🖨 AMinsider: VulcanForms’ Garrett Hawkins on Going from One Machine to Hundreds
Has the same recipe ever turned out differently in another oven?
Garrett Hawkins sees exactly the same challenge in metal additive manufacturing, reported by 3D Natives on Dec 22, 2026.
Image ? https://www.3dnatives.com/en/wp-content/uploads/sites/2/2026/12/AMINSIDER-Podcast-Banner-Cover-Email-Article-E.3-EN.jpg
Read more ? https://www.3dnatives.com/en/aminsider-vulcanforms-garrett-hawkins-aminsider-22122026

🖨 2027 Outlook & Predictions: Industrial Metal Additive Manufacturing
Metal 3D printing is in the driver’s seat right now.
Especially laser powder bed fusion (LPBF), with record orders, is growing quickly, reported by 3DPrint.com on Dec 22, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/11/VulcanForms-Production-Floor-in-Devens-Massachusetts-1024x819.png
Read more ? https://3dprint.com/337737/2027-outlook-predictions-industrial-metal-additive-manufacturing
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
