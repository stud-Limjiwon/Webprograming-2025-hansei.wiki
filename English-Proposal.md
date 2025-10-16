2025 HANSEI UNIVERSITY WEB-PROGRAMING
# BRIDGE - IoT-Connected Services for the Disabled
## Summary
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