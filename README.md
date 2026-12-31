# 매일 밤 미니 게임 아케이드 (daily-games)

아들과 매일 밤 하루에 한 개씩 함께 만드는 싱글 HTML 미니 게임 모음입니다.
GitHub Pages를 통해 별도 설치 없이 바로 플레이할 수 있습니다.

## 플레이 링크

- **전체 게임 목록 (허브)**: https://suya55.github.io/daily-games/
- **셈셈 수놀이: 네 왕국의 용사**: https://suya55.github.io/daily-games/games/semsem-heroes/
- **AR 스페이스 터렛: 구구단 디펜스**: https://suya55.github.io/daily-games/games/ar-space-turret/
- **붐 폭탄게임 (BOOM!)**: https://suya55.github.io/daily-games/games/boom/
- **조각 뒤집기 (REVERSI)**: https://suya55.github.io/daily-games/games/reversi/

## 폴더 구조

```text
daily-games/
├── .nojekyll
├── index.html                        # 전체 게임 허브 페이지
├── README.md
└── games/
    ├── ar-space-turret/
    │   └── index.html                # AR 스페이스 터렛: 구구단 디펜스
    ├── boom/
    │   └── index.html                # 붐 폭탄게임 (BOOM!)
    ├── reversi/
    │   └── index.html                # 조각 뒤집기 (REVERSI)
    └── semsem-heroes/
        └── index.html                # 셈셈 수놀이: 네 왕국의 용사
```

## 새 게임 추가 방법

1. `games/<영문-게임이름>/index.html` 경로로 싱글 HTML 파일을 저장합니다.
2. 루트의 `index.html` 안에 게임 카드 `<a class="card" href="./games/<영문-게임이름>/">...</a>`를 하나 추가합니다.
3. `main` 브랜치에 커밋하고 푸시하면 GitHub Pages에 자동으로 반영됩니다.
