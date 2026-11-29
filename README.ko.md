<!-- hass-standards:header:start -->
# MiniBig BLE for Home Assistant

MiniBig 창문 오프너와 PushMini/SwitchMini를 클라우드 계정이나 HubMini 없이 로컬 Bluetooth GATT로 제어하는 Home Assistant 커스텀 통합입니다.

[English](README.md) | **한국어**

<!-- hass-standards:badges:start -->
[![Release](https://img.shields.io/github/v/release/eigger/hass-minibig?style=flat)](https://github.com/eigger/hass-minibig/releases)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?style=flat)](#설치)
[![Home Assistant minimum](https://img.shields.io/badge/HA-%E2%89%A5%202025.8.0-41BDF5?style=flat)](hacs.json)
[![Tests](https://img.shields.io/github/actions/workflow/status/eigger/hass-minibig/tests.yml?branch=main&style=flat&label=Tests)](https://github.com/eigger/hass-minibig/actions/workflows/tests.yml)
[![Validate](https://img.shields.io/github/actions/workflow/status/eigger/hass-minibig/validate.yml?branch=main&style=flat&label=Validate)](https://github.com/eigger/hass-minibig/actions/workflows/validate.yml)
[![License](https://img.shields.io/github/license/eigger/hass-minibig?style=flat)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/eigger/hass-minibig/latest/total?style=flat&color=41BDF5&label=Downloads)](https://github.com/eigger/hass-minibig/releases)
<!-- hass-standards:badges:end -->
<!-- hass-standards:header:end -->

## 기기와 기능

- 창문 오프너: 위치·정지·이동 상태·배터리.
- PushMini: 신형/구형 프로필에 따라 기능이 다릅니다.
- SwitchMini: 단일 채널 켜기·끄기를 별도 옵션 없이 DP 0으로 지원하며, 2·3채널 설정은 미검증입니다.
- 연결·범위·실패·연결 시간 진단 센서. 미확인 기기는 프로필에서 확인된 기능만 제공하며 HubMini는 추가를 거부합니다.

[기기별 프로필·옵션·프로토콜 상세](docs/usage.ko.md)를 확인하세요. 구형 PushMini에는 배터리 DP가 없으며 펌웨어 변형을 같은 기기로 간주하면 안 됩니다.

## 요구사항

- **Home Assistant:** 2025.8.0 이상.
- **Bluetooth:** 기기 범위 안의 연결 가능한 Bluetooth 어댑터 또는 프록시. 광고 스캔과 활성 GATT 연결은 별도 조건입니다.
- **기기:** 지원되는 MiniBig 기기. Home Assistant가 `blesession`을 자동 설치합니다.

## 설치

<!-- hass-standards:installation:start -->
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=eigger&repository=hass-minibig)
<!-- hass-standards:installation:end -->

1. 위 배지를 클릭해 마켓플레이스에서 저장소를 엽니다.
2. 저장소를 직접 추가하려면 **설정 → 마켓플레이스 → 링크에서 추가**에서 <https://github.com/eigger/hass-minibig>을 입력합니다. 안내가 표시되면 GitHub 계정을 연결합니다.
3. **설치**를 선택합니다. 재시작 안내가 표시되면 Home Assistant를 재시작합니다. 설치가 끝나면 [설정](#설정)으로 이동합니다.

## 설정

공식 앱에서 최초 설치 유형·방향·이동 한계 캘리브레이션을 완료하고 앱 연결을 해제하세요. 원격 Bluetooth에는 [프록시 설정·추천 기기](https://github.com/eigger/blesession/blob/main/docs/bluetooth.ko.md)를 참고하세요.

가까이에서 기기 전원을 켭니다. Bluetooth 발견 알림에서 설정하거나 **설정 → 기기 및 서비스**에서 **MiniBig**을 추가합니다.

## 빠른 시작

커버와 스위치 엔티티로 제어합니다. 이동을 멈추려면 **개발자 도구 → 액션**에서 창문 엔티티에 `cover.stop_cover`를 호출하세요.

<a name="중요-제한"></a>

## 중요 제한사항

창문 이동 경로를 비우고 물리 모터 동작을 지켜보세요. raw 명령·공장 초기화·미확인 DP 재정의는 캘리브레이션을 변경하거나 기기를 움직일 수 있으므로 확인된 모델 매핑에만 사용합니다. **연결 유지** 기본값은 꺼짐입니다. 켜면 BLE 연결을 점유하여 공식 앱 연결을 막거나 배터리 사용량을 늘릴 수 있습니다. 배터리 보고 여부는 프로필에 따라 다릅니다.

기존 CLWM-B06 실물 관측은 상세 문서에 보존했습니다. 이번 공통화는 새 실물·프록시 보드·HA UI 검증을 뜻하지 않습니다.

## 문서

- [사용·프로필·옵션·raw 작업](docs/usage.ko.md) · [English](docs/usage.md)
- [Bluetooth 문제 해결·안전한 제보](docs/troubleshooting.ko.md) · [English](docs/troubleshooting.md)
- [BLE 프로토콜 (영문)](docs/BLE_PROTOCOL.md) · [아키텍처 (영문)](docs/ARCHITECTURE.md)
- [개발·실제 HA 테스트·의존성](docs/development.md)
- [공통 규칙·검증 기록](STANDARDS.md)

주소·기기 ID·raw 이벤트 payload·민감한 물리 상태는 로그 공개 전에 제거하세요.

<!-- hass-standards:support:start -->
## 지원

- [Issues](https://github.com/eigger/hass-minibig/issues): 버그를 신고하거나 기능을 요청하세요.
- [Discussions](https://github.com/eigger/hass-minibig/discussions): 질문하고 사용 경험을 공유하세요.
<!-- hass-standards:support:end -->

<!-- hass-standards:related-projects:start -->
<!-- hass-standards:related-projects:end -->

<!-- hass-standards:license:start -->
## 라이선스

[MIT License](LICENSE) 라이선스로 배포됩니다.
<!-- hass-standards:license:end -->
