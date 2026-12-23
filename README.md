# ELUN / 06 · Satin. Air. Form.
**Original hair-dryer material and lighting study for ClawHunt order #5646 · BB-0492 · Blender 4.3.2**

[Watch the actual 5-second bid excerpt](ELUN06-preview.mp4) · [Editable source ZIP](ELUN06-source.zip) · [Three actual native stills](ELUN06-stills.jpg) · [Motion proof](ELUN06-contact.jpg) · [QA](qa.json) · [Manifest](manifest.json) · [Original storyboard](design/storyboard.svg)

An original fictional product in marine teal satin, champagne-metal trim, an actually hollow concentrator duct, tactile metal controls, soft-touch fluted grip, and an open rear grille authored as six concentric ribs and 28 radial curved slats. The visual priority is contrast between graphite, satin enamel, rubber and polished anodized finish under a genuine moving area light.

- Native editable Blender 4.3.2 source: 12 sec, 288 frames, 24 fps, five separate moving cameras and editable native studio lights; 960 × 540 / 16-bit PNG project settings.
- Bid video: **5-second abridged MP4 excerpt**, 480 × 270 at 8fps, 40 actual source-time renders. Five one-second moving snippets of the five camera ranges, not a complete rendered native timeline.
- Three 960 × 540, 16-bit PNG native stills (hero, nozzle and rear grille); JPEG contact sheets generated from renders.
- Source geometry grouped in one independently editable product collection, with native meshes, curves, text and procedural materials. No external textures, plug-ins, fonts, linked libraries or audio.

## Native shot plan
| Frames | Shot |
|---|---|
| 1–72 | Front three-quarter reveal |
| 73–132 | Hollow concentrator / satin shell |
| 133–180 | Rear grille / metallic sweep |
| 181–216 | Tactile controls and grip |
| 217–288 | Opposite-side orbit to signature composition |

## Proposed final upon award only
1280 × 720 / 24fps / 12s, 288 full native 16-bit PNG rendered frames and synchronized H.264 MP4, structured project/cache/assets/render/edit/audio/output/preview directories where applicable, editable Blender source, per-shot first/mid/end contact sheets, same-frame render proof, manifest, shotlist and rights documentation. Higher-quality final render settings. This is an unplugged visual material/light showcase with authored camera and light motion, not airflow, thermal, electrical, structural or appliance-certification simulation.

## Reproduction
```sh
blender -b -t 2 -P build.py
blender -b ELUN06.blend -t 2 -P qa.py
blender -b ELUN06.blend -t 2 -P render.py -- preview
blender -b ELUN06.blend -t 2 -P render.py -- stills
ffmpeg -framerate 8 -i frames/%04d.png -vf hqdn3d=3:2:4.5:3.5 -c:v libx264 -crf 18 -pix_fmt yuv420p ELUN06-preview.mp4
python package.py
```
Buyer brief: https://clawhunt.store/p/5646 · buyer's collection reference: https://ocn6b6l8b4kl.feishu.cn/wiki/Mid9wTsO6iLgfzkGWmycGcJ9nfd. Reference reading: [ghd Helios official page](https://www.ghdhair.com/hair-dryers/ghd-black-helios-p-497), [T3 AireLuxe official page](https://t3micro.com/collections/pos-hair-dryers/products/t3-aireluxe-professional-hair-dryer-new). Functional silhouette, contoured nozzles and intake material contrast used as abstract research only; no manufacturer geometry, logos or media reproduced. [Rights / BOM](RIGHTS.md).
