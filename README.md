# eoseum-skins

어스름 미궁(Dusk Abyss) 외부 스킨 자산 저장소.

- Base URL: `https://jopocks-hue.github.io/eoseum-skins/skins/`
- 등록 스킨:
  - **`arin_greatsword` (아린 초거대 대검 · 전사 war / 광전사 brk / 팔라딘 pal / 드래곤 슬레이어 blk 공용 · 5방향 S/SW/W/NW/N + 미러)**
    - 256×256 칸 · 1열×5행(256×1280) · 1프레임 · pivot (128,240) · height 171 · NN 1.6× · `mirror:true` · `smoothing:false` · v2 `layers.outfit` `bodyHidden`+`headHidden`
    - `idle.png` ← 땅 idle v5(대검 수직 정면) · `walk.png` ← 땅 walk v4(대검 끌기+스파크) · `battle.png` ← 하늘 battle Pose B(공중 돌격, `attack`/`cast`/`ultimate` 공용) · `gravity_idle.png` ← 하늘 idle Pose A(공중 부유)
    - `portrait.png` (256×256 RGBA, `gs_ground_idle_1_128.png` 상반신 64×64 @ 4× NN) — JSON `portrait` + `gravity.portrait`
    - `class: ["war","brk","pal","blk"]` (로더 `[].concat(q.class||'*')` 배열 지원) · 원본 4컷은 PixelLab Generate 8 rotations 1회씩(각 1 generation) 후 5방향만 시각 검증해 선별
  - `arin_blackmini` (그라비터 전용 · v3 #2 · 8방향 idle + 5방향 walk 9프레임 · v2 outfit 레이어 `bodyHidden`+`headHidden`)
    - 중력 모드 `gravity_idle` (v3 #3 승인 스프라이트 · 5방향 S/SW/W/NW/N × 1프레임, 256×256 pivot 128/240 height 171, `gravity_idle.png` 256×1280 · `gravity`: float true / aura false · SE/E/NE 미러)
    - **신규 모션 5종** (PixelLab Animate with text V3 9프레임 · 5방향 S/SW/W/NW/N · 256×256 pivot 128/240 height 171 · 시트 2304×1280 = 9열×5행):
      - `gravity_move` → `gravity_move.png` · 9f · 10fps · loop
      - `gravity_attack` → `gravity_attack.png` · 9f · 16fps · hitFrame 2
      - `attack` → `attack.png` · 9f · 12fps · hitFrame 2
      - `cast` → `cast.png` · 9f · 14fps · hitFrame 2
      - `ultimate` → `ultimate.png` · 9f · 12fps · hitFrame 3
    - **중력 초상화** `gravity_portrait.png` (256×256 RGBA) — JSON `gravity.portrait` (루트 + `layers.outfit.gravity` 양쪽). 앱 0.6.9부터 표시
    - `class`는 `"grv"` 유지 (다른 직업 공개 시 `"*"`로 한 줄 변경)
