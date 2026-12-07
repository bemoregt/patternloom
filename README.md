# PatternLoom

사진 한 장을 넣으면 식탁보·벽지·패브릭용 **사방연속무늬(seamless repeat pattern)**로 바꿔주는
아주 작은 macOS 앱입니다.

- 입력 사진을 푸리에 축 근사(행 평균 + 열 평균 − 전체 평균)로 체크무늬/플래드 느낌으로 추상화
- 거울반전 타일링으로 상하좌우 경계가 완전히 이어지는 무늬 생성
- 패턴 강도 · 무늬 스케일 · 색상 수(k-means, 2~64색) 조절
- Finder에서 이미지를 창으로 드래그앤드롭하거나 사진 보관함에서 선택
- 생성한 무늬를 사진 앱에 바로 저장

## 설치

```bash
brew install --cask bemoregt/tap/patternloom
```

(Apple Silicon / Intel 모두 지원하는 유니버설 빌드입니다.)

설치 후 Applications 폴더에서 아이콘으로 실행하셔도 됩니다.

```bash
open -a PatternLoom
```

## 랜딩 페이지

https://bemoregt.github.io/patternloom/
