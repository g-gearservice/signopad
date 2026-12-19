# signopad
Sign'opad: unlock your Mac's lock screen with a signature on the trackpad that no one around you can see.

받기: [Releases](https://github.com/g-gearservice/signopad/releases) · [the.great.devtsby.com/works/signopad](https://the.great.devtsby.com/works/signopad/)

## 알아둘 점

- **서명은 비밀번호보다 약한 인증이다.** Sign'opad를 켜면 잠금화면을 푸는 길이 하나 더 생긴다. 서명을 옆에서 보고 속도까지 흉내 내는 사람이나, 같은 사용자 권한으로 도는 악성 코드까지는 막지 못한다.
- **맥 비밀번호가 금고 안에 암호화되어 저장된다.** 잠금화면에 대신 쳐 주려면 어쩔 수 없다.
- 서명을 5번 연속 틀리면 비밀번호 그리기와 키보드만 받는다.
- 재시동 뒤 첫 로그인(FileVault)은 macOS 비밀번호로만 한다.
- 잠금화면 위 패드와 트랙패드 터치는 **macOS 비공개 API**(SkyLight, MultitouchSupport)를 쓴다. 그래서 App Store에 올릴 수 없고 샌드박스도 쓰지 않는다. macOS 업데이트로 깨지면 패드가 안 뜰 뿐이고, macOS 로그인 자체에는 손대지 않는다.
- 서명 판정 문턱값은 아직 합성 데이터로 맞춘 값이다. 너무 자주 거절되거나 너무 쉽게 통과되면 이슈로 알려 주면 좋다.

## 요구 사항

- macOS 14 이상 (macOS 27에서 동작 확인)
- Secure Enclave가 있는 맥 (Apple silicon 또는 T2)
- 내장 트랙패드 또는 Magic Trackpad
- 손쉬운 사용 권한

## 지우기

설정에서 **Sign'opad 지우기**를 눌러 금고 파일을 지운 뒤, 앱을 휴지통에 버린다.

## 라이선스

Apache License 2.0. 전문은 [LICENSE](LICENSE) 파일을 본다.

Copyright © 2026 G.gear™ service, G.gear™ service alpha team, G.gear™ service vanguard team, G.gear™ service delta team and pistolinkr (The Great Devtsby).

위 이름들은 상표이며, 이 라이선스는 그 이름을 사용할 권리를 주지 않는다.

---

## English

Sign'opad unlocks your Mac's lock screen with a signature on the trackpad, much like a face unlock. When the Mac locks, nothing appears until you tap the empty screen with two fingers. Then a small "secure pad active" label appears below the notch and the cursor is parked at the bottom edge of the screen; your strokes are never drawn on screen, so people nearby cannot see your signature. Sign on the trackpad with one finger, and if it matches, Sign'opad types your Mac login password into the lock screen for you. Tap with two fingers to switch to drawing your password one letter at a time instead.

**Limits**
- A signature is weaker than a password, and Sign'opad cannot stop malware running as your own user.
- Your Mac password is stored inside the vault, encrypted.
- After five wrong signatures, only drawing or typing the password works.
- The first login after a restart still needs your macOS password.
- The lock-screen pad and raw trackpad input use private macOS APIs (SkyLight, MultitouchSupport). The app therefore runs without the sandbox, needs the Accessibility permission, and cannot ship on the App Store.

Sign'opad requires macOS 14 or later on a Mac with a Secure Enclave. It is licensed under Apache 2.0. The names in the copyright line are trademarks and are not licensed.
