<div align="center">

<a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/hanaka_haru">
  <img src="./characters/hanaka-haru/avatar.png" width="128" alt="하나카 하루 초상화" />
</a>

# 하나카 하루 (Hanaka Haru)

<sub>花香ハル · 花香晴</sub>

<p>
  <img src="https://img.shields.io/badge/WebGL2-Zero--SDK-2B2D31?style=flat-square" alt="WebGL2 Zero-SDK" />
  <img src="https://img.shields.io/badge/Parts-45%20RGBA%20PNG-C97B48?style=flat-square" alt="45 RGBA PNG Parts" />
  <img src="https://img.shields.io/badge/Rig-Schema%202-2B2D31?style=flat-square" alt="Rig Schema 2" />
  <img src="https://img.shields.io/badge/Locales-ko%20%C2%B7%20en%20%C2%B7%20ja%20%C2%B7%20zh-C97B48?style=flat-square" alt="5 Locales" />
  <a href="./characters/hanaka-haru/LICENSE.md"><img src="https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-555555?style=flat-square" alt="CC BY-NC-ND 4.0" /></a>
</p>

<p>
  <strong>LangCore Live2D Studio</strong>용 Zero-SDK WebGL2 캐릭터 패키지입니다.<br />
  정면 원화 한 장을 45개 네이티브 RGBA 레이어로 분해해 별도 Cubism SDK 없이 브라우저에서 바로 움직이게 만들었습니다.
</p>

<p>
  <strong><a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/hanaka_haru">LangCore Studio에서 바로 열기</a></strong> ·
  <a href="#캐릭터-소개">캐릭터 소개</a> ·
  <a href="#파츠-갤러리">파츠 갤러리</a> ·
  <a href="#별도-배포-없이-실행하기">실행 방법</a> ·
  <a href="#패키지-구조">패키지 구조</a> ·
  <a href="#라이선스">라이선스</a>
</p>

</div>

---

## 캐릭터 소개

<table>
  <tr>
    <td align="center" width="38%">
      <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/hanaka_haru">
        <img src="./master_front.png" width="290" alt="하나카 하루 전신 일러스트" />
      </a>
      <br />
      <sub>이미지를 누르면 LangCore Studio로 이동합니다</sub>
    </td>
    <td valign="top" width="62%">
      <p>
        <strong>하나카 하루</strong>는 시안·마젠타 라인이 들어간 크롭 후드 테크웨어를 입은 오리지널 캐릭터입니다. 짙은 갈색에서 크림색으로 이어지는 옴브레 단발과 둥근 수인 귀가 특징입니다.
      </p>
      <p>
        <code>nb3-live2d-studio</code> 파이프라인으로 45개 파츠를 분리했습니다. 헤드룸 여백을 둔 <code>996×1328</code> 논리 캔버스 위에 <code>schema: 2</code> 규격으로 리깅했습니다. 크롭 후드 상의(<code>jacket_torso</code>, <code>collar_back</code>, <code>sleeve_R</code>, <code>sleeve_L</code>)를 벗기면 안쪽 민소매 티(<code>body_inner</code>)와 맨팔(<code>arm_R</code>, <code>arm_L</code>)만 깔끔하게 남습니다. 고개를 돌리거나 표정을 바꾸면 물리 엔진에 맞춰 수인 귀가 탄성 있게 움직이고 허리 버클 스트랩은 진자 운동을 하며 플리츠 스커트도 함께 흔들립니다.
      </p>
      <table>
        <tr>
          <th align="left">항목</th>
          <th align="left">사양</th>
        </tr>
        <tr>
          <td>캐릭터 이름</td>
          <td>하나카 하루 · Hanaka Haru · 花香ハル · 花香晴</td>
        </tr>
        <tr>
          <td>강조 색상</td>
          <td><code>#C97B48</code> (카라멜 브라운)</td>
        </tr>
        <tr>
          <td>캔버스</td>
          <td><code>996×1328</code> (헤드룸 패딩을 넣은 논리 캔버스)</td>
        </tr>
        <tr>
          <td>파츠 수</td>
          <td>크롭한 네이티브 RGBA PNG 45개 (<code>rig.json</code> <code>schema: 2</code>)</td>
        </tr>
        <tr>
          <td>물리 포인트</td>
          <td>수인 귀 탄성, 앞·옆·뒷머리, 허리 버클 스트랩, 플리츠 스커트</td>
        </tr>
        <tr>
          <td>지원 언어</td>
          <td><code>ko</code> · <code>en</code> · <code>ja</code> · <code>zh-CN</code> · <code>zh-TW</code> (5개 로케일)</td>
        </tr>
        <tr>
          <td>제작</td>
          <td><a href="https://github.com/fregmented">fregmented</a></td>
        </tr>
      </table>
    </td>
  </tr>
</table>

## 파츠 갤러리

원본 일러스트([`hanaka_haru_default.png`](./hanaka_haru_default.png))에서 각 부위를 투명 배경 PNG로 따로 떼어냈습니다. 파츠마다 제자리 피벗과 메시 격자가 잡혀 있어 스텐실 클리핑과 Bézier 변형에 맞춰 자연스럽게 겹칩니다.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/head_fin_R.png" height="54" alt="오른쪽 수인 귀" />
      &nbsp;
      <img src="./characters/hanaka-haru/parts/head_fin_L.png" height="54" alt="왼쪽 수인 귀" />
      <br /><br />
      <strong>수인 귀</strong><br />
      <sub><code>head_fin_R</code> · <code>head_fin_L</code><br />머리 회전에 따른 탄성 움직임</sub>
    </td>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/hair_bangs.png" height="96" alt="앞머리 파츠" />
      <br />
      <strong>앞머리</strong><br />
      <sub><code>hair_bangs</code><br />얼굴 위 앞머리 그림자(<code>alpha 0.11</code>) 투영</sub>
    </td>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/back_hair.png" height="96" alt="뒷머리 파츠" />
      <br />
      <strong>뒷머리</strong><br />
      <sub><code>back_hair</code><br />갈색·크림 옴브레 단발 레이어</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/jacket_torso.png" height="96" alt="크롭 후드 재킷 파츠" />
      <br />
      <strong>크롭 후드 재킷</strong><br />
      <sub><code>jacket_torso</code> · <code>collar_back</code> · <code>sleeve_R/L</code><br />탈착 가능한 크롭 후드 상의 (벗으면 민소매 티 유지)</sub>
    </td>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/skirt_pleated.png" height="96" alt="플리츠 스커트 파츠" />
      <br />
      <strong>플리츠 스커트</strong><br />
      <sub><code>skirt_pleated</code><br />상체 움직임에 연동되는 스윙</sub>
    </td>
    <td align="center" width="33%">
      <img src="./characters/hanaka-haru/parts/strap_R.png" height="96" alt="오른쪽 허리 스트랩" />
      &nbsp;
      <img src="./characters/hanaka-haru/parts/strap_L.png" height="96" alt="왼쪽 허리 스트랩" />
      <br />
      <strong>허리 버클 스트랩</strong><br />
      <sub><code>strap_R</code> · <code>strap_L</code><br />좌우가 따로 움직이는 진자 물리 연동</sub>
    </td>
  </tr>
</table>

<details>
<summary>45개 전체 파츠 분류 보기</summary>

| 그룹 | 개수 | 포함 파츠 | 스텐실·표정 참고 |
|---|---:|---|---|
| 헤어 (`hair`) | 4 | `back_hair`, `hair_side_R`, `hair_side_L`, `hair_bangs` | `pack.json` 앞머리 그림자(`offsetY: 6`) 적용 |
| 바디 (`body`) | 9 | `collar_back`, `arm_R`, `arm_L`, `body_inner`, `neck_shadow`, `skirt_pleated`, `sleeve_R`, `sleeve_L`, `jacket_torso` | `neck_shadow`는 `body_inner`로 클리핑, 상의 4파츠 분리 탈착 가능 |
| 액세서리 (`accessory`) | 4 | `strap_R`, `strap_L`, `head_fin_R`, `head_fin_L` | 허리 스트랩과 수인 귀에 물리 연동 |
| 헤드 (`head`) | 1 | `face_base` | 얼굴 베이스 및 볼 홍조 |
| 얼굴·표정 (`face`) | 27 | 코 1, 양쪽 눈(흰자·홍채·하이라이트 2종·별빛 눈·위아래 속눈썹·쌍꺼풀·감은 눈) 18, 입(입안·혀·치아·열린 입술·삐죽 입·닫힌 입) 6, 눈썹 2 | 홍채·하이라이트·별빛 눈은 각 `eye_*_sclera`에, 혀·치아는 `mouth_cavity`에 스텐실 클리핑 |

</details>

## 별도 배포 없이 실행하기

이 저장소가 GitHub에 공개되어 있으면 별도 서버를 띄우지 않아도 LangCore Live2D Studio의 `?pkg=` 파라미터로 바로 불러올 수 있습니다.

```text
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/hanaka_haru
```

jsDelivr 영구 캐시가 필요하거나 특정 버전을 고정해 공유하려면 릴리스 태그를 뒤에 붙입니다.

```text
https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=fregmented/hanaka_haru@v1.0.0
```

저장소를 포크하거나 다른 공개 저장소에 올린 경우에는 `fregmented/hanaka_haru` 부분만 `<owner>/<repo>`로 바꿔 쓰면 됩니다.

## 패키지 구조

```text
hanaka_haru/
├── langcore.json                    # 통합 패키지 매니페스트 (schema: 1)
├── master_front.png                 # 투명 배경 정면 마스터 이미지 (864×1152)
├── hanaka_haru_default.png          # 원본 정면 설정화 일러스트
└── characters/
    └── hanaka-haru/
        ├── pack.json                # 캐릭터 메타데이터 및 5개 언어 문구
        ├── rig.json                 # Schema 2 리깅 데이터 (45파츠, 피벗, 스텐실 클립)
        ├── avatar.png               # 정사각 초상화 배지 (306×306)
        ├── LICENSE.md               # 아트워크 라이선스 전문 (CC BY-NC-ND 4.0)
        └── parts/                   # 45개 크롭 네이티브 RGBA PNG 파츠
```

- [`langcore.json`](./langcore.json): 캐릭터 목록과 패키지 기본 정보를 담는 루트 매니페스트입니다.
- [`characters/hanaka-haru/pack.json`](./characters/hanaka-haru/pack.json): 강조 색상(`#C97B48`), 앞머리 그림자 설정, 5개 언어(`ko`, `en`, `ja`, `zh-CN`, `zh-TW`) 표시 문구가 들어 있습니다.
- [`characters/hanaka-haru/rig.json`](./characters/hanaka-haru/rig.json): 45개 파츠의 Z-인덱스, 피벗 좌표, 메시 분할 수, 스텐실 클리핑 관계를 기록한 파일입니다.

## 라이선스

하나카 하루의 모든 아트워크, 레이어 분해 PNG, 초상화, 캐릭터 전용 리깅 데이터(`rig.json`, `avatar.png`, `parts/**`)에는 **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)** 라이선스가 적용됩니다.

- **허용 범위**: 개인 학습, 비상업 연구, 로컬 스튜디오 미리보기 및 테스트, 원작자 출처를 밝힌 비상업 전시
- **제한 범위**: 상업적 이용, 유료 SaaS·호스팅, 굿즈 판매, 저작자의 서면 허가 없는 수정본 및 분해 파츠 재배포

원화(`hanaka_haru_default.png`)에서 `nb3-live2d-studio` 워크플로와 `rigkit`(`schema: 2`)을 거쳐 45개 레이어를 모두 제작했습니다. 서드파티 Cubism `.moc3` 바이너리나 `.model3.json`, 재배포가 제한된 PSD 원본 파일은 들어 있지 않습니다. 자세한 내용은 [characters/hanaka-haru/LICENSE.md](./characters/hanaka-haru/LICENSE.md)에서 확인할 수 있습니다.
