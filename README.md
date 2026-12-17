# nolyeok-assets

No력 게임에 쓰는 그림 모음 (그림만 둡니다).

## 구조

```
faces/<상황>/k_<표정>.webp
```

- 상황: `money`(친구 돈 부탁 · 소녀1), `senior`(선배 업무 떠넘기기 · 회사원1), `insurance`(보험 권유 · 아는언니1), `family`(엄마 김장 호출 · 엄마1)
- 표정: `neutral`(무표정) `ask`(부드럽게 부탁) `doubt`(의심) `angry`(발끈) `plead`(호소) `accept`(수긍) `awkward`(민망하고 머쓱함)
- 288×288 투명 배경, 선 색 #0451DD 계열. 원본(1122×1402)에서 같은 자리(가로 74~1074, 세로 217~1217)를 잘라 줄였어요.
- `money`만 무표정(neutral)이 있어요. 나머지 세 상황은 ask · doubt · angry · plead · accept 다섯 장이고, 무표정 자리엔 게임이 ask를 써요.
- `family`에는 `awkward`(민망하고 머쓱한 표정)가 한 장 더 있어요.
- `legacy/neutral.svg`, `legacy/doubt.svg`: 그림 세트가 아직 없는 상황에서 쓰는 예전 선 그림이에요.
