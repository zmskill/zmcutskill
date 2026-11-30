# 音效库（跟着 skill 走）

skill 配音效时从这里选。以后补音效补到这里，再跑 `python3 scripts/sfx_library.py build assets/sfx-library` 重建记录。

- 218 个精选音效（主库 121 个 + `补缺/` 97 个，已精简淘汰低质感合成音、长氛围循环与无关欧美游戏人声）。`音效库记录.json` 给程序读，`音效库记录.md` 给人看，`记录草稿.json` 是分类和对齐方式的草稿（改它再重跑 build）。怎么记、怎么选、怎么配：`references/sound-library.md`。`试听.html` 和 `补缺/试听.html` 可在浏览器里逐个试听。
- **来源和许可**：168 个来自 Sonniss GDC 2026 免费音效包：免版税、可商用、无需注明出处，详见 Sonniss 官网（https://gdc.sonniss.com）和原包里的许可协议。50 个是 CC0（公共领域；Kenney、Wyzowl sfx-kit 合成、Freesound CC0 等，见每条的"来源"）。记录里每条都有"许可"一栏。
- 记录里分类、对齐方式是按文件名和原有说明起草的，没有逐个听过；用到哪个先看波形。
- 每条的"你的评价"空着：用户听过、用过之后说哪条好、哪条不对，填进去。
