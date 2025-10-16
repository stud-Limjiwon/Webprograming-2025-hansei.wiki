# 2025 HANSEI UNIVERSITY WEB-PROGRAMING 
## 한국어(KOREAN)

### BIRDGE
/{브랜드 로고](BRIDGE/로고.png)

_BRIDGE는 IoT 기반의 개인화 접근성 자동화 웹 서비스입니다. 본 웹 서비스는 장애인과 고령층이 수동적인 조작 장벽을 해소할 수 있도록, 개인화된 접근성 프로필을 정의하고 IoT 시스템에 연동될 데이터를 관리합니다._

**BRIDGE의 목표는 모든 사용자가 기술로부터 동등한 접근성을 누리도록 만드는 것입니다.**
### 프로젝트 기본 정보
| 항목 | 내용 | 
| :--- | :--- | 
| **프로젝트명** | BRIDGE |
| **비전** | IoT 연동을 위한 통합 접근성 프로필 관리 웹 서비스 |
| **수행 기간** | 2025년 9월 3일~ 2025년 12월 17일 |
| **핵심 기술** | 웹 프론트엔드(HTML/CSS/JavaScript) |
| **주요 대상** | 키오스크/은행 ATM 등 특정 기기 이용에 어려움을 겪는 장애인 |
| **UI/UX** | 피그마 프로토타입 (링크 첨부 예정) — 직관적 인터페이스와 단순한 접근성 설정 중심 설계 |

### 프로젝트 배경
#### 사회적 배경
  최근 공공기관, 은행, 상업시설 등에서 비대면 자동화 기기(키오스크, ATM) 사용이 급증하며 디지털 전환이 가속화되고 있습니다. 이러한 변화는 대다수 사용자에게 편리성을 제공하지만, 시각·지체·지적 장애인 등 접근성이 낮은 사용자에게는 새로운 디지털 장벽으로 작용하고 있습니다.
#### 문제 정의
현재 장애인 접근성 보조 시스템의 주요 한계는 다음과 같습니다.
- **수동적인 시스템**: 대부분의 보조 시스템은 사용자가 별도의 장치를 연결하거나 직접 설정을 수동으로 조작해야 하는 불편함이 있습니다.
- **물리적 장벽 미해결**: 기존의 웹 접근성 표준은 온라인 콘텐츠에 집중되어 있어, 물리적인 키오스크 환경에서의 개인 맞춤형 설정 문제를 해결하지 못하고 있습니다.
#### 해결책 및 필요성
IoT/BLE 기술을 활용하여 사용자가 특정 기기에 접근하는 순간 자동으로 사용자의 저장된 설정에 따라 맞춤형 접근성 기능이 활성화되고 범위 밖으로 벗어나면 자동으로 비활성화되는 선제적인(Proactive) 접근성 시스템 구축이 필요합니다.

### 특징 및 차별점
BRIDGE는 기존의 수동적 접근성 시스템의 한계를 극복하고, 개인 맞춤형 설정 데이터 관리에 집중하여 새로운 접근성 표준을 제시합니다.
| 비교 항목 | BRIDGE (제시 솔루션) | 기존 상용화된 솔루션 (배리어프리 키오스크) |
| :-- | :-- | :--|
| 작동 원리 | BLE/NFC 범위 감지 기반, 사용자 설정 데이터를 키오스크에 자동 전송. | 키오스크 화면 내 전용 버튼 터치 또는 QR/NFC 태깅을 통한 수동 활성화. |
| 최대 가치 | 사용자 개입 노력 제로를 목표로 한 선제적 시스템. | 사용자에게 여전히 시작점 조작을 요구하는 수동적 시스템. |

### 웹 클라이언트 시스템 아키텍처
![기술 스택](BRIDGE/이미지 추가.png)
  * `HTML`: WAI-ARIA 속성 및 의미론적 태그를 사용하여 접근성 설정 UI의 논리적 구조 구현.
  * `CSS`: 고대비 테마 및 반응형 디자인을 적용하여 다양한 화면과 시각적 니즈에 대응.
  * `JavaScript`: 사용자 설정 데이터를 로컬 저장소에 관리하고, QR/NFC 데이터 생성 및 렌더링 로직 구현.

### 프로젝트 주요 기능
- **개인화 프로필 설정 웹 UI 제공**:
시각(폰트, 대비) 및 조작(터치 영역) 보조 설정을 등록하고, 로그인된 스마트폰 연동을 통해 IoT 통신용 토큰을 생성하는 기능.

- **연동 데이터 QR 코드/NFC 출력**:
설정 완료 후, 키오스크가 읽을 수 있도록 프로필 ID가 포함된 QR 코드 또는 NFC 데이터를 화면에 동적으로 렌더링하는 로직 구현.

### 기대효과
BRIDGE 프로젝트는 사용자 경험과 사회적 가치를 동시에 높이며, 기술적 성과를 입증합니다.

## ENGLISH

### Summary
BRIDGE is an IoT-based web service for personalized accessibility automation. This web service helps users with disabilities and the elderly overcome manual operating barriers by defining personalized accessibility profiles and managing the data to be linked to the IoT system.

**Our Goal: To ensure all users can access technology with equal accessibility.**

### Project Basic Information

| Item | Content |
| :-- | :-- |
| Project Name | BRIDGE |
| Vision | Integrated Accessibility Profile Management Web Service for IoT Linkage |
| Duration | September 3, 2025 – December 17, 2025 |
| Core Technology | Web Frontend (HTML/CSS/JavaScript) |
| Target Users | Individuals with disabilities who face difficulties using specific devices like Kiosks/Bank ATMs |
| UI/UX | Figma Prototype (링크넣기) — Designed around intuitive interface and simple accessibility settings |

### Project Background
#### Social Context
The rapid increase in the use of automated self-service devices (kiosks, ATMs) in public institutions, banks, and commercial facilities has accelerated digital transformation. While this provides convenience to the majority of users, it acts as a new digital barrier for users with low accessibility, such as those with visual, physical, or intellectual disabilities.

#### Problem Definition
The main limitations of current accessibility support systems are:
 - **Manual System**: Most support systems require users to manually connect external devices or operate settings, leading to inconvenience.
 - **Unresolved Physical Barrier**: Existing web accessibility standards focus on online content, failing to address the issue of personalized settings in a physical kiosk environment.

### Solution and Necessity
Therefore, there is a need to build a Proactive accessibility system that leverages IoT/BLE technology. This system automatically activates personalized accessibility functions based on the user's saved settings the moment they approach a specific device, and automatically deactivates them when they leave the vicinity.

### Features and Differentiation
BRIDGE overcomes the limitations of existing manual accessibility systems, focusing on personalized settings data management to propose a new 
| Comparison Item | BRIDGE (Proposed Solution) | Conventional Solutions (Barrier-Free Kiosks) |
| :-- | :-- | :-- |
| Operation Principle | Based on BLE/NFC proximity detection; automatically transmits user settings data to the kiosk. | Manual activation via a dedicated on-screen button or QR/NFC tagging on the kiosk screen. |
| Maximum Value | Proactive system aiming for Zero Cognitive Load on the user. | Reactive system still requiring the user to initiate operation (start-point manipulation). |

### Web Client System Architecture
[Technical Stack Diagram](BRIDGE/이미지 추가.png)

  * `HTML`: Implements the logical structure of the accessibility settings UI using WAI-ARIA attributes and semantic tags.
  * `CSS`: Applies high-contrast themes and responsive design to accommodate diverse screens and visual needs.
  * `JavaScript`: Manages user settings data in local storage, and implements the logic for generating and rendering QR/NFC data.

### Project Core Features
 - **Provision of Personalized Profile Settings Web UI**:
A function to register and save visual (font, contrast) and operational (touch area) assistance settings, and to generate an IoT communication token through a linked, logged-in smartphone.
 - **QR Code/NFC Data Output for Linkage**:
A function to implement the logic for dynamically rendering the QR code or NFC data containing the Profile ID that the kiosk can read, after settings are finalized.

### Expected Outcomes
The BRIDGE project is expected to enhance user experience and social value while validating technical achievements.