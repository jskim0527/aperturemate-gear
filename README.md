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

잘못된 항목이 하나라도 있으면 앱은 받은 목록 전체를 쓰지 않고 지금 목록을 그대로 둡니다.

전체 목록은 앱 저장소에서 `dart run tool/export_gear.dart` 로 다시 만들 수 있습니다.
