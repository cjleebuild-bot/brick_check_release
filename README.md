# 브릭 체크 배포

레고 브릭 체크 앱(안드로이드)의 배포용 저장소입니다. 소스 코드는 없습니다.

- **설치 파일**: [최신 버전 다운로드](https://github.com/cjleebuild-bot/brick_check_release/releases/latest/download/brick_check.apk)
- `version.json`: 앱이 시작할 때 읽는 버전 정보

## 새 버전 배포 순서
1. 새 APK 를 Releases 에 올린다. 태그는 `v1.0.2` 처럼, **파일 이름은 항상 `brick_check.apk`**.
2. `version.json` 의 `latestVersion` 을 새 버전으로 바꾼다.
3. 강제 업데이트하려면 `minVersion` 도 같은 값으로 바꾼다. (현재 버전 < minVersion 이면 "업데이트 / 종료")
4. `message` 에 바뀐 내용을 적으면 업데이트 안내 창에 보인다.

Releases 를 먼저 올리고 `version.json` 을 나중에 바꿔야, 사용자가 받을 파일이 없는 상황이 생기지 않는다.
