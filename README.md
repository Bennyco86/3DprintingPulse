# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #344 - 2026-12-17

🔥 How Wētā Workshop 3D Printed the Perfect Husband in Wicker
In Wicker, Olivia Colman’s character orders the perfect husband.
He looks hand-woven, but he’s actually made of 3D printed TPU, reported by 3D Natives on Dec 16, 2026.
Image ? https://www.3dnatives.com/en/wp-content/uploads/sites/2/2026/12/Wicker-Cover-cover-version.jpg
Read more ? https://www.3dnatives.com/en/wicker-movie-weta-workshop-17122026

🚨 Revopoint Launches INSPIRE 3, a Four-Mode 3D Scanner at $699, Alongside Its Christmas Sale - https://3dprinting.com/
Revopoint Launches INSPIRE 3, a Four-Mode 3D Scanner at $699, Alongside Its Christmas Sale https://3dprinting.com/
Reported by Google News - 3D Scanners on Dec 15, 2026.
Read more ? https://news.google.com/rss/articles/CBMiZkFVX3lxTE5lSUw1aXJuM0Rha0V2OVpoSzNVYVJDcUhsWHV5dllkQU1DdDJnYVNPeVJTVldyTGg4X2NQN09zUUs4ZW1QTFBSd2hwUEI2WDVDX25QV1BycXgxMHZUcFN4YnJiQjhXZw?oc=5

📷 AI tool turns the humble phone camera into a precision 3D scanner ready for industrial use - Digital Trends
AI tool turns the humble phone camera into a precision 3D scanner ready for industrial use Digital Trends
Reported by Google News - 3D Scanners on Dec 16, 2026.
Read more ? https://news.google.com/rss/articles/CBMiiwFBVV95cUxQS0FKMGZmeGJSU0RlTzJJY3pPeUlocmQ1UDBWelczWmFwcjYxOHZjdElYYWdMVkZ0dGJsZ0tQVkhrZGFLTjFHdU95WWpjTllhSGJHV0pFbXZsNGdEa1VJS1h3NWFWQlB0QjJralZBanVRMmJKcjNWWDFIazJNVFF3ZnU0WjJXWWVIX09J?oc=5

📷 Revopoint INSPIRE 3D Scanner on Sale for Christmas: From Real Object to Digital Model - 3Druck.com
Revopoint INSPIRE 3D Scanner on Sale for Christmas: From Real Object to Digital Model 3Druck.com
Reported by Google News - 3D Scanners on Dec 15, 2026.
Read more ? https://news.google.com/rss/articles/CBMixwFBVV95cUxNcHlnemFrVHV0RXpaN1ZlQ2RRYkRzVnhfLXJmYUMxZEhId2gtUl9ibUpNLXpJTnNMU3Fjb3NUU1V3TF9YMEw2OU5uczRMRjZ6VWduUjF1ano4c2Y4OGg0X0h5VlVldWlYck1yZGowbFBIaDJzZFR5bEc0SVl2Rm9GWnI2SHBNQ2YwZ3dBWkhzNmc2aG1zYXh4TjdlNjJ3a05SOHoxcWNWS3AwbVpqbGpfQm9ZS2xoUHU2Y2dURkpaZ1ZnQk9FOUhF?oc=5

💻 LEGO 3D Prints the Mechanism for Its New Clock
The Danish toy giant LEGO has added a new 3D-printed part to its collection.
Following the train and the miniature piano, the clock mechanism from the new “Clock Tower” set joins the LEGO Icons series, reported by 3D Natives on Dec 15, 2026.
Image ? https://www.3dnatives.com/en/wp-content/uploads/sites/2/2026/12/Cover_LEGO-cover-version.jpg
Read more ? https://www.3dnatives.com/en/lego-3d-prints-clock-16122026

🖨 3D Printing Industry review of the year: Where the money went in the first half of 2026
For every RMB 100 of gross profit Creality earned selling 3D printers in 2025, it earned roughly RMB 1 from a business with nearly three times the gross margin.
That smaller business consisted largely of paid memberships and commissions on 3D models traded through Creality Cloud, reported by 3D Printing Industry on Dec 16, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/09/PXL_20260824_023348409-scaled-1-360x240.jpg
Read more ? https://3dprintingindustry.com/news/3d-printing-industry-review-of-the-year-where-the-money-went-in-the-first-half-of-2026-290426

🖨 Self Healing 4D Printing Materials Research at EPFL
Researchers at Switzerland’s École Polytechnique Fédérale de Lausanne (EPFL) have looked into 4D printing materials.
A team has created reconfigurable self-healing materials using an inexpensive, commercial MONO3-MZ4 DLP printer from, reported by 3DPrint.com on Dec 16, 2026.
Image ? https://3dprint.com/wp-content/uploads/2026/12/epfl2.jpg
Read more ? https://3dprint.com/338764/self-healing-4d-printing-materials-research-at-epfl

🖨 Johannes Gutenberg University Mainz cuts lab costs and lead times with the HT90
The Streb group at Johannes Gutenberg University Mainz prints PEEK labware on a Prusa Pro HT90, replacing long waits and higher machining costs.
Reported by Prusa Blog on Dec 16, 2026.
Image ? https://assets.prusa3d.com/cdn-cgi/image/trim.left=3,trim.top=0,trim.width=1920,trim.height=894,width=698,height=325,fit=cover,quality=85,format=auto/https://storage.googleapis.com/prusa3d-content-prod-14e8-asset-manager-prod/e5e5ccd1-a73a-4e4e-98cf-49bab65c05b8.jpg
Read more ? https://blog.prusa3d.com/jgu-mainz-cuts-lab-costs-with-the-ht90
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
