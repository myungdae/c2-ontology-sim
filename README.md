# c2-ontology-sim

**대대급 런타임 운영 온톨로지 C2 지휘결심 시뮬레이션** — 상황 인식 → 런타임 온톨로지 추론 → COA 3안 → 지휘관 선택 → MCP 실행 → BDA 피해평가 → 온톨로지 재입력까지 이어지는 **Closed Loop 지휘결심**을 한 화면에서 시연하는 정적 웹 프로토타입입니다.

> 시연용 프로토타입입니다. 표시되는 수치·좌표·부대 편성은 모두 시나리오 가정값이며 실제 작전 데이터가 아닙니다.
> K-DEX 2026 LIG D&A 부스 C2 콘셉트를 참고해 구성했습니다.

## 무엇을 보여주는가

| 단계 | 화면 요소 | 내용 |
|---|---|---|
| 1. 상황 인식 | 전장상황도(COP) | 대대 작전 지역, 적 위협 반경, 주보급로(MSR), 아군 자산을 SVG 지도로 표시 |
| 2. 상황 주입 | INJECT 패널 | “적 증원 발생”, “통신 두절” 등 이벤트를 주입하면 온톨로지가 즉시 재계산 |
| 3. 런타임 온톨로지 | ONTO 패널 | 개체(아군·위협·시설·링크)와 관계, 추론 근거를 실시간으로 표시 |
| 4. 방책 생성 | AI 에이전트 방책 COA ×3 | 온톨로지 근거에 따라 3개 방책(COA)을 조건·위험도와 함께 제시 |
| 5. 지휘결심 | 지휘결심 파이프라인 | 지휘관이 방책을 선택하고 승인 |
| 6. 집행 | MCP COMMAND BUS | 승인된 방책이 MCP 명령으로 아군 자산에 하달되고, 집행 로그가 귀속됨 |
| 7. 피해평가 | BDA | 집행 결과 피해평가를 반영하면 지도·위협도·가동률이 갱신 |
| 8. Closed Loop | 온톨로지 재입력 | BDA 결과가 온톨로지로 되돌아가 다음 사이클 판단의 입력이 됨 |

## 실행 방법

`index.html` 단일 파일입니다. 별도 빌드·서버·외부 CDN 의존이 없습니다.

- 로컬: `index.html`을 브라우저로 열면 바로 동작합니다.
- 모바일: 콘솔형 레이아웃으로 iPhone·Android 브라우저에서도 열립니다.

## 배포

루트에 `index.html`이 있으므로 정적 호스팅 어디에나 그대로 올릴 수 있습니다.

- **AWS Amplify Hosting**: 저장소를 연결하면 빌드 설정 없이(root, `index.html`) 바로 배포됩니다.
- **S3 + CloudFront**: `index.html`을 버킷 루트에 업로드하고 정적 웹 호스팅 또는 CloudFront 오리진으로 연결합니다.
- **Nginx**: 웹 루트(`/usr/share/nginx/html` 등)에 `index.html`을 두면 `/`에서 열립니다.
- **GitHub Pages**: Settings → Pages → Source를 `Deploy from a branch` / `main` / `/ (root)`로 지정하면 `https://myungdae.github.io/c2-ontology-sim/`에서 열립니다.

## 구성

```
index.html   # 전체 시뮬레이터 (HTML + CSS + JS 단일 파일, 무의존)
README.md
```

## 참고

- 런타임 운영 온톨로지(Runtime Operational Ontology): 정적 지식그래프가 아니라 작전 중 계속 갱신되는 온톨로지를 판단의 근거로 쓰는 접근.
- COA(Course of Action): 지휘관이 선택하는 방책. 본 시뮬레이터는 3안을 제시합니다.
- MCP(Model Context Protocol): 승인된 방책을 에이전트가 실제 자산 명령으로 집행하는 통로로 표현했습니다.
- BDA(Battle Damage Assessment): 집행 후 피해평가. 결과가 온톨로지로 재입력되어 순환이 닫힙니다.
