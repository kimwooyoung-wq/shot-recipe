[![홍콩 노을 촬영 시연](docs/harbour.jpg)](https://kimwooyoung-wq.github.io/shot-recipe/)

**[▶ AI 구도와 줌 시연](https://kimwooyoung-wq.github.io/shot-recipe/)** · [사진 출처](https://unsplash.com/photos/A4exB9E_-64)


**[📷 화면 체험하기](https://kimwooyoung-wq.github.io/shot-recipe/)　 ·　 [기능 정리 PDF](docs/shot-recipe.pdf)　 ·　 [15주 과제](https://github.com/kimwooyoung-wq/shot-recipe/issues)　 ·　 [PR 제출 안내](CONTRIBUTING.md)**

[첫 주 가입과 과제 제출 따라하기](WEEK01.md)

## 샷레시피는 어떻게 찍나요?

친구에게 휴대폰을 건넬 때 원하는 사진을 먼저 보여 주세요. 점선에 맞춰 잠깐 멈추면 앱이 얼굴 밝기와 색감을 조절하고 셔터를 누릅니다. Android 모바일 캡스톤의 개발 시안입니다.

![점선 안내와 촬영 전후 비교](docs/1.jpg)

### 노을 사진을 카페에서 다시 찍는 법

1. 스냅에서 노을 사진을 골라 **이 사진처럼 찍기**를 누릅니다.
2. **건네주기**를 켜면 친구에게 “조금만 더 낮게”라는 안내가 들립니다.
3. 구도가 90% 이상 맞고 흔들림이 멎으면 미리보기가 바뀝니다.
4. 결과를 비교하고 **2번**에 저장합니다. 카페에서 2번을 누르면 따뜻함은 유지하면서 노출을 다시 계산합니다.

```mermaid
flowchart LR
 A[참고 사진] --> B[자세와 빛 분석] --> C{구도와 정지 확인}
 C -->|이탈| B
 C -->|고정| D[줌과 색감 미리보기] --> E[촬영] --> F[레시피 저장]
 F --> A
```

[15주 과제표](PLAN.md) · [처음 제출하는 법](CONTRIBUTING.md) · [기능 원문](SPEC.md) · [주차별 이슈](https://github.com/kimwooyoung-wq/shot-recipe/issues)

팀장 김우영  /  지도교수 김태리 교수님  /  팀원 김재겸, 김원광, 김선한, 신기훈

## 빛이 바뀌면 설정도 달라져요

| 저장하는 느낌 | 카페 실내 | 한강 노을 |
|---|---|---|
| 오른쪽 1/3 · 따뜻함 +3 · 얼굴 우선 | 노출 +0.3 예시 | 노출 +1.0 예시 |

<details><summary>건네주기와 음성 안내 보기</summary>

![건네주기](docs/2.jpg)
</details>

<details><summary>레시피 저장과 스냅 공유 보기</summary>

![저장](docs/3.jpg)
![피드](docs/4.jpg)
![공유](docs/5.jpg)
</details>

## 개발 로드맵

| 기간 | 시연할 결과 |
|---|---|
| 01–02주 | 시연폰에서 구도 고정과 색감 효과 검증 |
| 03–08주 | 촬영 → 건네주기 → 레시피 재사용 |
| 09–12주 | 스냅과 안전한 공유, 대회와 일기 |
| 13–15주 | 블라인드 비교와 60초 부스 시연 |

Kotlin · Jetpack Compose · CameraX · MediaPipe Pose · ML Kit · Room · Supabase
