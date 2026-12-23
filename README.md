# ApertureMate 장비 목록

ApertureMate 앱의 설정 > **웹에서 장비 정보 받기** 버튼이 받아 가는 카메라·렌즈 목록입니다.

앱이 읽는 주소:
https://raw.githubusercontent.com/jskim0527/aperturemate-gear/main/gear.json

## 장비 더하기

`gear.json` 의 `cameras` 또는 `lenses` 에 한 항목을 더해 `main` 에 올리면,
앱을 다시 만들지 않아도 버튼을 눌러 받을 수 있습니다. 앱에 이미 있는 이름이면 이 파일의 값이 앞섭니다.

```json
{ "brand": "Sony", "name": "α7C II", "sensor": "fullFrame", "mount": "sonyE" }
{ "brand": "Sony", "name": "FE 100-400mm F5.6-8 OSS", "mount": "sonyE",
  "minMm": 100, "maxMm": 400, "apWide": 5.6, "apTele": 8 }
{ "brand": "Viltrox", "name": "AF 40mm F1.2 Pro (E)", "mount": "sonyE",
  "minMm": 40, "apWide": 1.2, "cropOnly": true }
```

- `sensor`: `fullFrame`, `fullFrameCanon`, `fullFrameLumix`, `apsc`, `apscCanon`, `apscNikon`, `mft`, `gfx`, `oneInch`
  또는 `{"name": "중형", "widthMm": 43.8, "heightMm": 32.9, "fullFrame": false}`
- `mount`: `sonyE`, `canonRF`, `nikonZ`, `fujiX`, `fujiG`, `lMount`, `mft`
- `minMm`/`maxMm`: 초점거리(mm). 단렌즈는 `maxMm` 를 뺍니다.
- `apWide`/`apTele`: 광각·망원 끝 개방 조리개. 고정 조리개면 `apTele` 를 뺍니다.
- `cropOnly`: APS-C 전용 렌즈만 `true`. 풀프레임 바디 목록에는 나오지 않습니다.

## 렌즈 선예도

렌즈 항목에 `sharpness` 를 넣으면 앱이 렌즈 카드에 선예도 등급을 색으로 보여 줍니다. 값은 [Lenstip](https://www.lenstip.com/lenses_reviews.html) 리뷰의 "Image resolution" 쪽에서 글로 적힌 숫자를 옮깁니다(그래프만 있는 값은 넣지 않음).

```json
"sharpness": {
  "source": "lenstip",
  "mtf50": 85.8,
  "decent": 40,
  "fNumber": 2.8,
  "focalMm": 85,
  "camera": "Sony A7R II/III",
  "url": "https://www.lenstip.com/674.4-Lens_review-Sony_FE_85_mm_f_1.4_GM_II_Image_resolution.html"
}
```

- `mtf50`: 화면 가운데에서 가장 높게 나온 MTF50 값(lp/mm). 리뷰가 "70 넘음", "거의 80"처럼 적었으면 그 숫자를 넣고 `"approx": true`
- `decent`: 그 리뷰가 밝힌 "괜찮은 화질" 기준(lp/mm). 소니 42MP 바디는 39~41이라 40. 시험 카메라마다 기준이 달라서 등급은 `mtf50 ÷ decent` 로 매깁니다
- `fNumber`, `focalMm`: 가장 높은 값이 나온 조리개와 초점거리. 모르면 뺍니다
- `camera`: 시험 카메라, `url`: 그 리뷰의 해상력 쪽 주소

등급 기준은 맨 위 `sharpnessScale` 에서 바꿉니다. `min` 은 `mtf50 ÷ decent` 의 아래 끝이고, 위에서부터 처음 맞는 등급을 씁니다.

| 등급 | mtf50 ÷ decent | 소니 42MP 기준 |
|---|---|---|
| Outstanding | 2.0 이상 | 80 lp/mm 이상 |
| Excellent | 1.8 이상 | 72 이상 |
| Very Good | 1.6 이상 | 64 이상 |
| Good | 1.4 이상 | 56 이상 |
| Average | 1.2 이상 | 48 이상 |
| Bad | 그 아래 | |

## 조리개·초점거리별 등급

렌즈 항목에 `grades` 를 넣으면 앱이 추천값과 장비 카드에 그 조리개·초점거리의 등급을 보여 줍니다. 지금 값은 sonyalpha.blog 리뷰의 등급을 정리한 엑셀(Sony Lenses Sharpness 2025.08)에서 옮겼습니다.

```json
"grades": {
  "source": "sonyalpha.blog",
  "points": [
    { "focalMm": 20,
      "center": { "4": "Excellent", "5.6": "Outstanding", "8": "Excellent" },
      "edge":   { "4": "Good", "5.6": "Very Good", "8": "Very Good" } }
  ]
}
```

- `points`: 잰 초점거리마다 한 개. 단렌즈는 하나
- `center` / `edge`: 화면 가운데 / 가장자리 등급. 칸 이름은 맨 위 `gradeColumns` 의 열 이름(`1.4` = F1.2·F1.4, `2` = F1.8·F2, `2.8`, `4`, `5.6`, `8`, `11`, `16` = F14·F16)
- 등급: `Outstanding`, `Excellent`, `Very Good`, `Good`, `Average`, `Bad`. 원본에 "Avg / Good"처럼 두 등급 사이로 적힌 칸은 낮은 쪽을 넣었습니다
- 앱은 고른 초점거리에 가장 가까운 줄을 쓰고, 그 조리개 칸이 비었으면 가장 가까운 칸을 씁니다
- 엑셀에만 있던 소니 E 마운트 렌즈 279개도 `lenses` 에 더했습니다. 초점거리와 개방 조리개는 렌즈 이름에서 읽었고(T 값만 적힌 시네 렌즈는 그 값), 텔레컨버터를 끼운 초점거리의 등급은 뺐습니다. 이름이 헷갈리는 35-150mm 두 개(탐론·삼양)는 넣지 않았습니다

잘못된 항목이 하나라도 있으면 앱은 받은 목록 전체를 쓰지 않고 지금 목록을 그대로 둡니다.

전체 목록은 앱 저장소에서 `dart run tool/export_gear.dart` 로 다시 만들 수 있습니다.
