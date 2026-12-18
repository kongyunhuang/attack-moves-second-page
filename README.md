# The attack moves second, interactive page

**Open the page at https://kongyunhuang.github.io/attack-moves-second-page/**

This repository serves the interactive page of [The attack moves second](https://github.com/kongyunhuang/attack-moves-second), our entry to the SkillCorner × PySport Analytics Cup 2.0. Pick a moment from the 20 A-League matches, drag a defender, and watch the attackers reply. The positioning engine runs in your browser and gives the same numbers, to the last bit, as the Python package in the main repository.

The method, the code and every step to rebuild the page, including the files in `data/`, are in the main repository. The main repository leaves `data/` out because the competition asks for code without data; this repository carries it so the page can run online.

three.js ships in `vendor/`. The page loads its 3D post-processing from cdn.jsdelivr.net and its typefaces from Google Fonts, so it looks best with an internet connection. It works on desktop and on phones.

## Data

The files in `data/` are built by `acup.webdata` in the main repository from two SkillCorner releases.

- SkillCorner open data (https://github.com/SkillCorner/opendata), tracking, events and phases of play for 20 A-League 2024/25 matches, MIT licence, Copyright (c) 2020 SkillCorner.
- SkillCorner open body pose (https://huggingface.co/datasets/SkillCorner/opendata-bodypose), body-pose key points for matches 1925299 and 1996435, MIT licence.

## Licence

MIT, see `LICENSE.md`, which also carries the notices for SkillCorner's data, the pitch control model after LaurieOnTracking, three.js and the Quaternius player model.
