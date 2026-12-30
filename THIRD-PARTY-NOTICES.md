# Third-party data and attribution

This app prototype includes the `za-anatomy` pack from RustOnAna v0.2.1. Upstream release asset `RustOnAna-v0.2.1-android-arm64.apk`, SHA-256 `f103dd6f96873b6699b1faec101214cac27f8453f827767e54c1030ac49a0485`. Pack contents are the upstream `anatomy.json`, `model.glb`, `i18n/vi.json`, and `manifest.toml`.

## Z-Anatomy

Authors: Lluís Vinent Juanico, with contributions from Gauthier Kervyn. Source: <https://github.com/LluisV/Z-Anatomy>. License: Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0), <https://creativecommons.org/licenses/by-sa/4.0/>. RustOnAna exports and modifies the model from Z-Anatomy's `Startup.blend`, including mesh processing and GLB/JSON packaging. The derived data remains under CC BY-SA 4.0.

## BodyParts3D

Attribution: “BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International.” License: CC BY 4.0, <https://creativecommons.org/licenses/by/4.0/>. Citation: Mitsuhashi et al. (2009), “BodyParts3D: 3D structure database for anatomical concepts,” Nucleic Acids Research, <https://doi.org/10.1093/nar/gkn613>.

## Anatomy notes and RustOnAna source

Pack notes are from Wikipedia via Z-Anatomy text blocks and are identified as CC BY-SA 4.0 in the upstream README. Preserve each note's source URL in `anatomy.json`. RustOnAna source is MIT licensed, copyright (c) 2026 DVG3. This prototype's app code is separate from the RustOnAna source and does not claim its MIT license applies to anatomy data.

The original RustOnAna README is available at <https://github.com/DVG3/RustOnAna/blob/v0.2.1/README.md> and contains the upstream full data attribution.

## Three.js

The viewer bundles Three.js, copyright © 2010-2026 three.js authors, under the MIT License. The complete license text is included in `THREE-LICENSE.txt`.
