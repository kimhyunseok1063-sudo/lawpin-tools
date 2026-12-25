# LAWPIN (로핀) 생활법률 미니 계산기

법률·노무·세무 통합 상담 플랫폼 **로핀(lawpin.co.kr)** 의 생활법률 미니 계산기·가이드 모음입니다.
GitHub Pages로 제공되며, 모든 계산은 브라우저 안에서만 이뤄지고 입력값은 서버로 전송되지 않습니다.

## 사이트

- 메인 목록: https://kimhyunseok1063-sudo.github.io/lawpin-tools/
- 헬스장 환불액 계산기: https://kimhyunseok1063-sudo.github.io/lawpin-tools/gym-refund/

## 구성

```
.
├── index.html              # 계산기 목록 메인 페이지
└── gym-refund/
    └── index.html          # 헬스장 환불액 계산기 (공정거래위원회 소비자분쟁해결기준 체력단련장업)
```

## 새 계산기 추가하기

1. `gym-refund/` 처럼 계산기 이름의 폴더를 만들고 `index.html` 을 넣습니다.
2. 루트 `index.html` 의 "지금 쓸 수 있는 계산기" 목록에 카드(`<a class="tool" href="./폴더명/">`)를 추가합니다.
3. `main` 브랜치에 커밋 · 푸시하면 GitHub Pages에 자동 반영됩니다(보통 1분 이내).

## 안내

- 계산 결과는 공정거래위원회 소비자분쟁해결기준 등의 일반적인 참고치이며, 실제 금액이나 법적 판단과 다를 수 있습니다.
- 문의·상담: https://lawpin.co.kr · Google Play: https://play.google.com/store/apps/details?id=kr.lawpin.app
