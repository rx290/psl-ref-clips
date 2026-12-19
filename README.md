# psl-ref-clips

Reference videos of Pakistan Sign Language (PSL) signs, served by GitHub Pages so the Sign Capture recorder
(https://rx290.github.io/sign-capture/) can play them inline on phones and laptops.

## Source and licence

All 788 clips are the pk-hfad-1 dataset of the sign-language-translator project by Mudassar Iqbal (signs taught at Hamza
Foundation Academy for the Deaf, Lahore): https://github.com/sign-language-translator/sign-language-datasets

Licence: Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/

Changes: files were only renamed to URL-safe names (`clips/<label>.mp4`, lower case, every run of other characters
replaced by `-`). The video content is unchanged, byte for byte. `clips.json` lists every file with its original
label in releases v0.0.3 and v0.0.2 and its size.

Why a copy: GitHub release assets are sent as downloads (`application/octet-stream`, `attachment`) from a short-lived
signed URL on another host, which the recorder's Content-Security-Policy does not allow and some phones will not play
inline. GitHub Pages serves these files as `video/mp4` from the same origin as the recorder.

No other videos are in this repository. In particular no FESF / psl.org.pk dictionary videos.
