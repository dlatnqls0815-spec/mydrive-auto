# 인수인계 (Codex·Claude 공용)

기준: **2026-11-20**. 저장소 `dlatnqls0815-spec/mydrive-auto`, 로컬 브랜치 `master` → 원격 `main`(강제 Push 금지).
이 문서를 먼저 읽고 `README.md` → `docs/DESIGN.md`(아래쪽이 최신) → `docs/INSTALL.md` 순서로 본다.

## 0.4.15 엑셀 연동 1틱·복귀 지연 제거 및 비활성 타이머 초기화 (2026-12-16, 실차 설치 완료)

- 실차 주행 로그(`events.log`·`imu2.csv`) 진단 반영:
  - `PedalController`: 마이 드라이브 비활성(`!active`)·정지(`halted`) 시 잔여 `lastAboveMs`를 초기화하고 주행 중(`moving`)일 때만 유지 타이머를 갱신해, 모드 진입 직후 `pedal 0%`로 잠깐 오작동하던 현상 제거.
  - `CarMain`: `pedalController.update()`를 `engWants` 계산 앞으로 이동해 엔진 → 서스펜션·핸들 연동 1틱(0.1초) 지연 제거 및 엔진 정지(`halted`) 시 오연동 방지.
  - `DampingController`: 외부 연동(`linkedHigh`) 스포츠 진입 시 3초 `dwell` 대신 1초 안전 간격(`min(minDwellMs, 1000L)`) 적용.
- 버전: 모듈·서개모 엔진 0.4.15, 헤드유닛 앱 0.4.12(code 28)·휴대폰 앱 0.5.10(code 23) 그대로. `tools/check.py` 341개 통과.
- 실차 설치(2026-12-16): `nemesis install --update`로 0.4.15 설치, DEX md5 `1851c25a…0ac69835` 일치, `Service k8ecs: found` 확인.

## 0.4.14 상태 줄에 자이로 회전 `yaw=` 추가 — 홈 위젯 횡G 좌우 표시용 (2026-12-15, 빌드만, 차량 미설치)

- 사용자 요청(홈 테마 1.0.42 작업 중): 마이 드라이브 분할 위젯의 횡G를 좌우로. `AccelLateral.lateralMilliG`는 크기(부호 없음)라,
  `CarMain` 상태 줄의 `turns=` 뒤에 `yaw=<°/s 소수 1자리>`를 붙였다(`yawStatusLocked`). 값은 `GyroCalibrator.yawDegPerSec()` —
  내비 GPS 방위로 부호·배율을 학습한 값(실차 2026-11-16 `gyro scale learned -0.0118… segments=5`), **양수 = 방위 증가 = 오른쪽 회전**.
  학습 전·자이로 1초 넘게 끊김·속도 모름·정차면 `yaw=?`. 판단·제어 동작은 그대로(표시용 값만 추가).
- 홈(`k8-ccnc-home-theme` 1.0.42 `MyDriveWidget.latDir`)은 |yaw| < 1.5 → 직진, 양수 오른쪽, 음수 왼쪽, 없음(옛 모듈) → 예전 막대.
- 버전: 모듈·서개모 엔진 0.4.14, 헤드유닛 앱 0.4.12(code 28)·휴대폰 앱 0.5.10(code 23) 그대로. `tools/check.py` 337개 통과.
  산출: `private/nemesis/k8ecs.damping-0.4.14.zip`(sha256 `c9542584…5dba`), `D:\AI 통합\네메시스\deliverables\마이드라이브자동-0.4.14(.zip)`.
- 실차 확인할 것(설치는 사용자 승인 후): 코너에서 위젯 '◀ 왼쪽'/'오른쪽 ▶'이 실제 방향과 같은지. 반대면 `yawStatusLocked` 부호만 뒤집기.

## 0.4.13 0.4.12 변경 되돌림 — 0.4.11 동작 복귀 (2026-12-01, 스토어 업데이트용 빌드)

- NEMESIS Package Store에 `k8ecs.damping` `0.4.12`가 이미 등록된 상태이므로, 스토어 업데이트(더 높은 `package-version` 필요)를 위해 버전을 `0.4.13`으로 올리고 `0.4.12` 변경 사항을 `0.4.11` 동작으로 되돌렸다.
  - 엑셀 값 2배 배율(`PEDAL_SCALE = 2f`) 제거 → `getAccelPdlVal` 원본 값 그대로 사용(`0.4.11`과 동일).
  - 헤드유닛·휴대폰 앱 상태 갱신 주기 `POLL_MS` 0.1초 → 0.2초(`0.4.11`과 동일).
- 버전: 모듈·서개모 엔진 0.4.13, 헤드유닛 앱 0.4.12(code 28), 휴대폰 앱 0.5.10(code 23).
- **차량 상태 확인 (2026-12-04 18:22, Claude):** 사용자 설치 지시로 무선 ADB 접속, 속도 0.0 확인. 이미 0.4.13이 설치돼 있었다
  (`pkg-info` installed-version 0.4.13, events.log 첫 `started 0.4.13`은 12-03 16:38 — 스토어/USB로 설치된 것으로 보임, 이번엔 다시 설치하지 않음).
  설치 DEX md5 `756d31e3…a64d617c`가 빌드와 같음, `io.github.k8ecs.car.CarMain` 1개(다른 CarMain은 이지 억세스 `k8ea`), 헤드유닛 앱 0.4.12(code 28).
  설정: 서스 자동 켜짐(100 km/h·여유 10), 엔진 엑셀 30%, 클러스터 켜짐(테마 2), 앰비언트 빨강 켜짐, 복귀 대기 0초.

## 0.4.12 엑셀 2배·화면 0.1초 (2026-11-29, 빌드만, 차량 미설치)

- 사용자 보고: 엑셀을 끝까지 밟아도 50%까지만 나온다. `getAccelPdlVal` 값을 2배로 바꾸고 100%에서 자른다(`Binder.PEDAL_SCALE`).
  같은 기준값(예: 30%)이 이제 실제 페달 30%에서 스포츠가 된다(전에는 실제 60%). 로그의 엑셀 열도 2배 값이다.
- 헤드유닛·휴대폰 앱 상태 갱신 0.2초 → 0.1초(`SettingsPanel.POLL_MS`). 모듈의 읽기 주기 0.1초와 같다.
- 버전: 모듈 0.4.12, 헤드유닛 앱 0.4.11, 휴대폰 앱 0.5.9. 검사 337개 통과.
- 실차 확인할 것: 풀악셀에서 100% 근처가 나오는지.

## 0.4.11 과속 경고 중 앰비언트 상태 무시 (2026-11-23 20:52 차량 설치, 실차 경고 상황 미확인)

- 사용자 보고: 스포츠 빨강 뒤 순정·사제 모두 원래 색으로 돌아오지 않음. 차량 기록 11-23 20:33:32 스포츠 시작(빨강 `00fa00040051`) →
  20:33:49~20:34:00 과속 카메라 경고(순정 상태가 `00ff0032001d`로 1초마다 밝기 11/1 깜빡임) → 20:34:13 스포츠 끝, 그러나 복귀 명령 없음.
  모듈이 경고 깜빡임 색을 사용자의 직접 변경으로 보고 원래 색을 지웠다.
- 수정: logcat에 `LightService:D`를 더해 `NaviCameraAlertState, mTempCameraAlertState : 1/0`을 읽는다(`CarLog.cameraAlert`).
  경고 중과 끝난 뒤 1.5초는 순정 앰비언트 상태를 저장하지 않고 앰비언트 판단을 멈춘다. 경고 색 `00ff0032001d`도 항상 무시한다.
  경고 중 스포츠가 끝나면 경고가 끝난 뒤 원래 색으로 복귀한다.
- 검사 337개 통과(새 시험 4개). 모듈·서개모 엔진 0.4.11, 서개모 카드 0.3.6 빌드. 헤드유닛 앱은 0.4.10 그대로.
- 20:52 사용자 승인·속도 0 확인 뒤 설치. 설치 DEX md5 `8b10170c…9fd45c`가 빌드와 같음, `CarMain` 1개(시작 때 옛 프로세스 소켓 경고 1회는 정상 범위).
  설치 시점 순정 앰비언트는 앞선 실패로 빨강 `00fa00040051`에 남아 있었고 저장된 원래 색이 없어 모듈이 되돌리지 않는다 → 사용자가 순정 설정에서 색을 다시 골라야 한다.
- 같은 날 사제 쪽도 고쳤다: 휴대폰 중계 0.5.7(`k8-ambient-sync`, 20:48 설치)이 경고 뒤 스포츠 빨강 대신 기본색으로 돌아간다.

## 0.4.10 앰비언트 복귀 실패 재시도 (2026-11-20)

- **2026-11-23 06:15 차량 설치(Claude):** 속도 0 확인 뒤 `nemesis install --update`로 모듈 0.4.10·헤드유닛 앱 0.4.10 설치.
  설치 DEX md5 `0b36ca0e…5d70ab`가 빌드와 같음, `CarMain` 1개만 실행, `started 0.4.10`. 시작 시 클러스터 테마 3(C)·연동 1(꺼짐),
  순정 앰비언트 `00a9002300ef` 밝기 11·연동 1(꺼짐). 사용자 요청으로 **설치만** 했고 스포츠 전환·복귀 시험은 하지 않았다.
  앰비언트 차량 중계 0.4.5와 앰비언트 휴대폰 앱은 사용자 지시로 설치하지 않았다(차량 중계 0.4.4 그대로).

- 최초 복귀와 3초 뒤 재시도가 모두 실패하면, 두 번째 실패를 확인한 시점부터 5초 뒤 순정 상태를 요청한다. 새 응답이 아직 스포츠 빨강일 때 원래 색을 마지막으로 한 번 더 보낸다.
- 사용자가 다른 색을 선택했거나 상태를 확인할 수 없으면 추가 색 명령을 보내지 않는다. 최종 실패 시 원래 색을 보관하며 앱의 도구 → 정지 해제로 다시 시도할 수 있다. 실차 확인은 대기 중이다.

## 0.4.9 늦은 스포츠 표시 응답 복귀 (2026-11-20)

- 순정과 사제 모두 빨강에서 복귀하지 않는 경우가 보고됐다. 차량 ADB 오프라인으로 해당 실차 기록은 미확인이다. 오프라인 검사에서 스포츠가 먼저 끝났을 때 3초를 넘긴 전환 응답이 원래 색을 잃게 하는 경로를 재현했다.
- 원래 색과 테마를 보관해 뒤늦게 스포츠 표시가 확인돼도 설정된 0~5초 복귀 대기와 최소 3초 송신 간격에 맞춰 복귀한다. 첫 전환은 기존대로 최대 2회 송신한다. 응답 대기 중 사용자가 다른 값을 고르면 취소한다.
- 코어 검사 327개 통과. 모듈·서개모 엔진 0.4.9를 빌드했고, 헤드유닛 앱 0.4.9·마이 드라이브 휴대폰 앱 0.5.7과 서개모 카드 0.3.6을 함께 패키징했다. 0.4.9 차량 모듈 설치 및 실차 검증 대기.

## 0.4.8 순정·사제 색 동기화와 복귀 대기 (2026-11-20)

- 07:13 KST에 사용자 정차 확인과 차속 0을 확인한 뒤 차량에 설치했다. 모듈 0.4.8·헤드유닛 0.4.9, DEX 검증, 단일 CarMain 실행 및 순정 앰비언트 상태 수신을 확인했다. 앰비언트 중계 업데이트와 스포츠 전환·복귀 시험은 대기 중이다.
- 사용자가 순정 색은 그대로이고 사제만 빨강으로 바뀐 뒤 복귀하지 않는다고 보고했다. 모듈은 K8 순정 색상 선택과 상태 응답에 기록된 빨강 `00fa00040051`를 시도하고, 색 송신 600ms 뒤 상태를 재요청한다. 실제 순정 점등은 정차 시험 대기 중이다.
- 헤드유닛·휴대폰 설정의 스포츠 표시와 서개모 카드에서 클러스터·앰비언트 공통 복귀 대기를 1초 단위로 0~5초 설정한다. 기본 0초와 최소 송신 간격 3초를 적용한다. 스포츠에 다시 진입하면 대기 시간이 초기화된다.
- 사제 동기화에는 차량 중계 0.4.5와 Galaxy 중계 0.5.4를 사용한다. 이전 앱을 함께 쓸 경우 Galaxy 앱의 '마이 드라이브 스포츠 빨강'을 끈다. 두 중계 새 버전은 마이 드라이브 RGB를 순정 상태 응답에서 받는다.
- 첫 정차 시험에서는 순정 앰비언트의 드라이브 모드 연동을 끄고 순정 색을 확인한 뒤, 0초와 5초를 각각 시험한다. 순정·사제의 시작/복귀와 `ambRgb`, `ambLink`, 모듈의 `no feedback for ambient` 기록을 대조한다.

## 0.4.7 검수와 빌드 (2026-11-20)

- 앰비언트 스포츠 빨강 옵션과 클러스터·앰비언트 즉시 복귀를 검수했다. 마지막 송신과의 최소 간격 3초를 유지한다.
- 두 기능 모두 복귀 명령이 확인되기 전까지 원래 값을 보관한다. 첫 복귀에 응답이 없으면 1회 재시도하고, 두 번째에도 응답이 없으면 해당 기능을 멈춘다. 대기 중 수동 변경은 우선한다.
- 코어 검사 312개 통과. 차량 DEX·서개모 훅·두 APK를 빌드하고, APK 서명 및 배포 ZIP의 중첩 파일 무결성을 검증했다. 배포 버전은 차량 모듈·서개모 엔진 0.4.7, 헤드유닛 0.4.8, 휴대폰 0.5.6, 서개모 카드 0.3.5다.
- 실차 시험과 GitHub 반영은 대기 중이다. 먼저 차량 연결과 정차 상태를 확인하고 사용자 승인 후 설치한다. 정차 시험에서는 마이 드라이브에서 클러스터 연동을 끈 뒤 두 기능을 각각 켜서 스포츠 진입과 복귀를 관찰한다. 앰비언트는 `ambRgb`로 원래 색과 복귀 결과를 확인하고, 순정 스포츠 모드에서도 따로 확인한다.

## 한 줄 요약

K8 GL3 하이브리드(Gen5W, Android 4.4.2) 헤드유닛에서 **마이 드라이브** 항목(서스펜션·핸들·엔진)을 속도·횡G·엑셀에 따라
자동으로 노멀↔스포츠로 바꾸는 NEMESIS 모듈과 설정 앱이다. 순정 설정 화면과 같은 `setIndividualDriveMode`만 쓴다.
0.4.5부터 **클러스터 스포츠 테마**(스포츠 상태일 때 고른 테마 A~D로, 끝나면 원래 테마로) 옵션이 있다. 기본은 꺼짐.

## 이전 차량 설치 상태 (2026-11-20 05:16 설치, 05:20 헤드유닛 재부팅 후 정상)

| 위치 | 버전 | 산출물 |
|---|---|---|
| NEMESIS `k8ecs.damping` 차량 모듈 | **0.4.6** (dex md5 `78561e12…10606`) | `private/nemesis/k8ecs.damping-0.4.6.zip` |
| 헤드유닛 설정 앱 `io.github.k8ecs.hu` | **0.4.7** (code 23, 모듈 zip에 같이 들어 있음) | `private/hu/k8-ecs-hu.apk` |
| 휴대폰 앱 | 0.5.5 빌드만, 미설치 | `private/phone/k8-ecs-phone.apk` |
| 배포 묶음 | 0.4.6 | 작업 공간 `deliverables/마이드라이브자동-0.4.6.zip` |

사용자 설정은 그대로다(자동 전환 켜짐, 서스펜션 60 km/h, 엔진 엑셀 30% 등). **클러스터 옵션은 꺼져 있다.**
GitHub 릴리스는 v0.4.3이 최신이다. 0.4.5/0.4.6 릴리스는 실차 확인 뒤에 만든다(0.4.4는 만들었다가 지웠다).

## 클러스터 스포츠 테마 — 실차에서 알아낸 것 (2026-11-20)

- 호출: `IUSMService`(`com.hkmc.usm.IUSMService`, 등록 이름 **`com.hkmc.micom.usm`**), get `0x22b`(=555), set `0xc4`(=196, 값 1..4), 연동 get `0x1ac`(=428).
  확인용 adb 명령: `service call com.hkmc.micom.usm 555`(현재 테마), `service call com.hkmc.micom.usm 428`(연동).
- 값: **1=A, 2=B, 3=C** 실차 확인(D=4는 추정). 순정 메뉴와 모듈 모두 MICOM `USM_CLU_SET_ETC_C_REQ`(0x1124) `01 <값>`을 보낸다.
- 순정 '드라이브 모드 연동': `1` 꺼짐, `2` 켜짐. 켜면 테마 값이 `15`로 보이고 차가 모드별 화면을 정한다.
  사용자 결정: **연동을 꺼야 이 기능이 작동한다**로 한다(0.4.6에서 연동 켜짐이면 전환하지 않고 상태 `cluster=link_on`, 화면에 안내).
  순정 메뉴에서 테마를 직접 고르면 연동이 꺼진다. 사용자 참고: 순정 스포츠 모드의 테마는 B.
- 시험 결과:
  - 0.4.5, 연동 꺼짐, **순정 스포츠 모드**: 모듈이 C(3)를 두 번 보냈지만 바뀌지 않아 `HALT cluster: no feedback twice`.
  - 같은 명령을 **에코**에서 `service call`로 보냈을 때는 바로 바뀌었다(3 → 다시 1로 되돌림).
  - 따라서 순정 스포츠 모드 중에는 클러스터가 테마 변경을 받지 않는 것으로 보인다. **마이 드라이브(0x06)에서는 아직 시험 전.**

## 남은 일 (우선순위 순)

1. **마이 드라이브에서 클러스터 전환 시험** (정차, 연동 꺼짐, 드라이브 모드 마이 드라이브):
   먼저 `service call com.hkmc.micom.usm 196 i32 2`로 한 번 보내 바뀌는지 보고 원래 값으로 되돌린다. 바뀌면 앱에서 옵션을 켜고
   마이 드라이브 자동이 항목을 스포츠로 올릴 때(엑셀 30% 이상 등) 바뀌었다가 바로 돌아오는지 본다. 주행 중 확인은 사용자에게 맡긴다.
2. **순정 스포츠 모드 처리 결정**: 지금은 스포츠 모드(0x03)도 스포츠 상태로 보아 명령을 보내고, 받지 않으면 두 번 만에 멈춘다(halt는 '정지 해제'나 재시작 전까지 유지).
   1번 결과를 보고 사용자에게 "순정 스포츠 모드는 제외(마이 드라이브만)"로 바꿀지 묻는다. 바꾸면 `CarMain.isSportActiveLocked()`에서 `MODE_SPORT` 줄을 빼고 문서·화면 문구를 고친다.
3. 실차 확인이 끝나면 GitHub 릴리스(`python tools/build_release.py` 결과)를 만든다. 사용자 확인 후.
4. 휴대폰 앱 0.5.5 설치(USB, 사용자 휴대폰).
5. 앰비언트 스포츠 빨강 실차 시험

## 하지 말 것 / 주의

- **`nemesis service stop/start`로 이 모듈을 다시 켜지 않는다.** 모듈은 uid system으로 돌고 NEMESIS 루트는 그 프로세스를 끌 수 없어서(`Operation not permitted`)
  stop이 실제로 끄지 못하고, start할 때마다 모듈이 하나씩 늘어난다(2026-11-20에 3개까지 늘어 헤드유닛 재부팅으로 정리).
  설치는 `nemesis install --update`가 옛 프로세스를 바꿔 준다. 그래도 중복이 보이면(아래 확인 방법) 사용자 승인 후 `adb reboot`.
  중복 확인: `adb shell 'nemesis root -c "ps"' | grep app_process` 후 각 pid의 `/proc/<pid>/cmdline`에서 `io.github.k8ecs.car.CarMain`이 하나인지 본다.
- 차량 명령(Binder 송신)·설치·새 송신 시험은 사용자 승인 후, 먼저 logcat에서 속도 0(`getSpeed_KMHUnit() = 0.0`)을 확인한다.
- `private/`, `captures/`, `.tools/`, APK·서명키·VIN·MAC·IP·휴대폰 serial은 커밋·외부 전송 금지. 이 저장소는 **공개**다.
- 사용자는 쉬운 한국어로 소통하고, 차에 반복해서 가는 것을 부담스러워한다. PC 분석 먼저, 현장 확인은 묶어서.

## 검사·빌드·설치 (Git Bash)

이 PC의 JDK 17·Android SDK·adb 실제 경로는 저장소 밖(작업 공간 `docs/AI_HANDOFF.md` 맨 위)에 적어 둔다. 공개 저장소라 여기엔 쓰지 않는다.
API 19 jar는 `<SDK>/platforms/android-19/android.jar`.

```bash
export JAVA_HOME="<JDK17>"
SDK=<SDK>
python tools/check.py                                   # 0.4.6 기준 core tests passed: 227
python tools/build_phone.py --sdk $SDK --jdk "$JAVA_HOME"
python tools/build_phone.py --target hu --sdk $SDK --jdk "$JAVA_HOME"
python tools/build_car_dex.py --target car  --jdk "$JAVA_HOME" --android-jar $SDK/platforms/android-19/android.jar
python tools/build_car_dex.py --target hook --jdk "$JAVA_HOME" --android-jar $SDK/platforms/android-19/android.jar
python tools/build_seogaemo.py && python tools/build_nemesis.py && python tools/build_release.py
```

버전: 모듈 `car/.../CarMain.java` `VERSION`, `tools/build_nemesis.py` `PACKAGE_VERSION`, `seogaemo/k8-mydrive-engine/module.properties`는 같은 값으로 맞춘다.
헤드유닛 앱 `hu/AndroidManifest.xml`, 휴대폰 앱 `phone/AndroidManifest.xml`은 따로 올린다.

차량 설치(사용자 승인 후, 차량 무선 ADB 주소는 사용자에게 받는다 — 기록 금지):
`MSYS_NO_PATHCONV=1 adb -s <car> push private/nemesis/k8ecs.damping-<ver>.zip /data/local/tmp/` →
`adb -s <car> shell 'nemesis install --update /data/local/tmp/k8ecs.damping-<ver>.zip; rm /data/local/tmp/k8ecs.damping-<ver>.zip'` →
`adb -s <car> shell 'nemesis root -c "md5 /data/nemesis/apps/k8ecs.damping/bin/k8-ecs-car.dex"'`를 빌드한 dex와 비교 →
`adb -s <car> shell 'nemesis root -c "cat /data/nemesis/logs/k8ecs.damping/events.log"'`에서 `started <ver>` 확인.
헤드유닛 셸에는 `tail`·`sed`·`find`·`wc`가 없다. 파일은 PC로 가져와서 본다.
