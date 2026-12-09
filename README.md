# Quality3Ds Daily 3D Printing News

## Latest Pulse
<!-- PULSE:START -->
### 3D PRINTING PULSE #336 - 2026-12-09

💻 nurb Releases Free iPhone and iPad App for Designing 3D Printable Parts Through AI Chat
nurb has released version 1.2.0 of its free iPhone and iPad app, which lets users request 3D printable parts from an AI agent by typing, dictating or sending a photo, then view the result in 3D.
The app works as a companion to the nurb desktop application, reported by 3D Printing Industry on Dec 08, 2026.
Image ? https://3dprintingindustry.com/app/uploads/2026/12/Captura-de-pantalla-2026-12-07-a-las-4.26.55-p.m.jpg
Read more ? https://3dprintingindustry.com/news/nurb-releases-free-iphone-and-ipad-app-for-designing-3d-printable-parts-through-ai-chat-257777

♻️ Siraya Tech Enters Pellet 3D Printing With Low-Warp ABS and ASA - All3DP
Siraya Tech Enters Pellet 3D Printing With Low-Warp ABS and ASA All3DP
Reported by Google News - 3D Printing on Dec 08, 2026.
Read more ? https://news.google.com/rss/articles/CBMijgFBVV95cUxNenBIWHkwNGJwTVEyOVFfZ3Q3UmlZRVN1elZleXFZZzh1aE1DSVNwZ0ZPRVpWTGRZSVFlbWtPZFVWamxaNHlmd0JyYW9QMnB5dTFkMXRTOGpqbHR6ZGg4RDFOZ25SYVVNUjZCWllZTE5peXQ3ZnI0ZlJtTXNsTTM0OUxBM3RRMXY2Njkyekln?oc=5

🖨 At Formnext, HBD showcases industrial-scale metal AM applications as it scales up in EMEA
HBD, one of the world’s leading metal AM hardware OEMs, used its booth at Formnext 2026 in Frankfurt to show that its laser powder bed fusion systems already produce end-use parts at industrial volumes.
The parts on show ranged from titanium smartphone hinges counted in the hundreds of thousands to aluminum structural frames for luxury … The post At Formnext, HBD showcases industrial-scale metal AM applications as, reported by VoxelMatters on Dec 08, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/HBD-Digital-Manufacturing-Expo-Stand-150x150.jpg
Read more ? https://www.voxelmatters.com/at-formnext-hbd-showcases-industrial-scale-metal-am-applications-as-it-scales-up-in-emea

💻 Tripo AI introduces its H3.5 foundation model for print-ready 3D generation
Tripo AI has introduced H3.5, the newest 3D native foundation model in its H series, which converts a single reference image into a 3D asset prepared for 3D printing and high-poly game production.
Keeping proportions, structures and fine features while also generating the parts of an object the reference does not show, H3.5 was first … The post Tripo AI introduces its H3.5 foundation model for print-ready 3D, reported by VoxelMatters on Dec 08, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Tripo-AI-H3.5-release-03-150x150.jpg
Read more ? https://www.voxelmatters.com/tripo-ai-introduces-its-h3-5-foundation-model-for-print-ready-3d-generation

🚀 Airbus Développement backs Verne AM’s laser-sintered Luneburg lenses
Airbus Développement has backed Verne Advanced Manufacturing, a startup in Plaisir, near Paris, that uses selective laser sintering of high-performance polymers to produce RF lenses for radar, satellite...
Verne AM said the backing would help it mature its technologies, expand its industrial capacity and supply lightweight, field-ready components to aerospace, … The post Airbus Développement backs Verne AM’s, reported by VoxelMatters on Dec 08, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/Airbus-Verne-AM-01-150x150.jpg
Read more ? https://www.voxelmatters.com/airbus-developpement-backs-verne-ams-laser-sintered-luneburg-lenses

🚀 Marforged FX10 now supports copper 3D printing
Markforged, which continues to be a wholly owned subsidiary of Nano Dimension after a planned acquisition by Stratasys fell through last month, has introduced copper 3D printing for the Markforged FX10 industrial 3D...
The Markforged FX10 was launched in November 2023 as a modular printing platform for continuous fiber–reinforced composites with a higher level … The post Marforged FX10 now supports copper 3D printing appeared first, reported by VoxelMatters on Dec 08, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/markforged-copper-1-150x150.jpeg
Read more ? https://www.voxelmatters.com/marforged-fx10-now-supports-copper-3d-printing

🏠 AIRBUS Développement supporting Verne Advanced Manufacturing's development of proprietary SLS 3D printing technology
Verne AM’s technology suite combines proprietary in-house software with an SLS 3D printing technology designed for high-performance materials.
Reported by TCT Magazine on Dec 08, 2026.
Image ? https://storage.ghost.io/c/f0/da/f0da4f6a-82b1-46cf-ab14-3cc5e6b2d473/content/images/2026/12/verne_am_luneburg_printing_sls.jpg
Read more ? https://www.tctmagazine.com/airbus-developpement-supporting-verne-advanced-manufacturings-development-of-proprietary-sls-3d-printing-technology

📰 Functional 3D printed gearbox features in new LEGO clock tower
The LEGO Group has designed and implemented a 3D printed mechanical gearbox into the center of its Icons Clock Tower set, which is due for release at the start of 2027.
The mechanism drives the hands of the tower’s clock face, and allows builders to set the time by turning a dial hidden in the … The post Functional 3D printed gearbox features in new LEGO clock tower appeared first, reported by VoxelMatters on Dec 08, 2026.
Image ? https://www.voxelmatters.com/wp-content/uploads/2026/12/LEGO-clock-tower-02-150x150.jpg
Read more ? https://www.voxelmatters.com/functional-3d-printed-gearbox-features-in-new-lego-clock-tower
<!-- PULSE:END -->

This repo hosts the latest Quality3Ds Daily Pulse.

## Automation Notes
- auto_daily.py skips stories with titles containing "news briefs".

- Image recovery reads embedded RSS images and article Open Graph/Twitter metadata; transient feed errors and unconditional HTTP 304 responses are retried. Google News links without publisher images can still appear without thumbnails.
- Model deduplication recognizes new alphanumeric model names (including H3C) without editing a model list. Further coverage of an already featured model is suppressed; substantive follow-ups require manual curation. Archived daily notes are retained; repeated stories are omitted from the public ten-edition feed.
- Run regression checks with `py -m unittest -v test_pulse` from this folder.
