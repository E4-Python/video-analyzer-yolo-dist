# video-analyzer-yolo

RTSP 스트림·녹화 파일을 YOLO 로 분석해 프레임마다 원시 검출(박스·클래스·신뢰도)을 남기는 추출기입니다. 이 저장소는 공개 배포 저장소입니다. 소스는 비공개이고, 이 저장소에는 배포 파일(Release 첨부)과
최신 정식판의 설치 스크립트·예시 설정(main 브랜치)만 있습니다.

## 설치

최신 정식판을 설치합니다. 첫 설치 때는 설정 파일도 만듭니다. 지원 플랫폼은 Windows(x86_64), Linux(x86_64·aarch64, glibc 2.28 이상)이며
aarch64 는 64비트 Raspberry Pi OS·Debian 입니다(실제 Raspberry Pi 에서는 확인하지 못했습니다).

### Linux

```bash
curl -fsSL https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/install.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/install.ps1 | iex
```

옛 Windows(PowerShell 5.1 이하)에서 받기가 TLS 오류로 실패하면 명령 앞에 아래 한 줄을 붙입니다.

```powershell
[Net.ServicePointManager]::SecurityProtocol = 'Tls12';
```

### 판 고정 설치

특정 판을 설치하려면 [Release](https://github.com/E4-Python/video-analyzer-yolo-dist/releases) 의 설치 스크립트를 씁니다.
`<태그>` 자리에 `v1.0.0` 처럼 Release 태그를 넣습니다.

```bash
curl -fsSL https://github.com/E4-Python/video-analyzer-yolo-dist/releases/download/<태그>/install.sh | bash
```

파일로 실행할 때는 Release 첨부 `install.ps1`(BOM 있음)을 씁니다. 이 저장소 main 의 `install.ps1` 은 `irm | iex` 전용입니다
(BOM 없음, 한글 Windows PowerShell 5.1 에서 파일로 실행하면 파싱 오류).

```powershell
iwr https://github.com/E4-Python/video-analyzer-yolo-dist/releases/download/<태그>/install.ps1 -OutFile $env:TEMP\video-analyzer-yolo-install.ps1 -UseBasicParsing; if ($?) { powershell -ExecutionPolicy Bypass -File $env:TEMP\video-analyzer-yolo-install.ps1 }
```

`;` 만 쓰면 받기가 실패해도 옛 파일이 실행되므로 `if ($?)` 로 묶었습니다.

Release 첨부의 무결성은 `SHA256SUMS` 로 확인합니다(`sha256sum -c SHA256SUMS --ignore-missing`).

### 오프라인 설치

인터넷이 있는 PC 에서 묶음 zip 을 만들어 옮깁니다(플랫폼마다 zip 하나, 기본 모델 `yolo11n` 포함).

```bash
curl -fsSL https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/download.sh | bash
```

```powershell
irm https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/download.ps1 | iex
```

오프라인 PC 에서 zip 을 풀고 `sh setup.sh`(Windows `powershell -ExecutionPolicy Bypass -File setup.ps1`)를 실행합니다.
한 플랫폼만 만들려면 `--os linux-x86_64|linux-arm64|windows`(환경변수 `OFFLINE_OS`)를 줍니다.

## 사용

1. 설정 파일(Linux `~/.config/video-analyzer-yolo/config.yaml`, Windows `%APPDATA%\video-analyzer-yolo\config.yaml`)에서
   `rtsp_base_url`(카메라 주소)과 필요하면 `infer_fps`·`model`·`raw_dir` 를 고칩니다.
   예시: [config.example.yaml](https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/config.example.yaml)
2. 확인: `video-analyzer-yolo live --dry-run`(`video-analyzer-yolo -v` 는 설치된 판)
3. 실행: `video-analyzer-yolo live`(녹화 파일은 `batch`), 임시 실행은 `background start`
4. 상시 실행: `video-analyzer-yolo service install`(Linux systemd 사용자 유닛, Windows 작업 스케줄러)

Raspberry Pi 5 는 `infer_fps: 2` 로 시작합니다. 계산값이며 실측이 아닙니다. Pi 4 는 1 부터 확인합니다(추정).

## 업데이트

설치 명령을 다시 실행합니다. 우리 패키지만 다시 설치하므로 torch 는 다시 받지 않고, 돌던 서비스는 멈췄다가 다시 시작하며
설정은 건드리지 않습니다. 오프라인은 새 묶음에서 `setup` 을 다시 실행합니다.
깨진 설치는 `--force`(환경변수 `VIDEO_ANALYZER_YOLO_FORCE=1`)로 전부 다시 설치합니다.

## 제거

```bash
curl -fsSL https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/uninstall.sh | bash
```

```powershell
irm https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/uninstall.ps1 | iex
```

등록한 서비스와 `background start` 실행을 멈추고 프로그램을 지웁니다. 설정·로그·모델·녹화·원시 데이터와 uv·Python 은 남기고
경로를 알려 줍니다. 서비스를 해제하지 못하면 프로그램을 지우지 않고 종료 코드 1 로 끝납니다(Windows 는 관리자 PowerShell 에서 다시 실행).

## 문서

| 자료 | 내용 |
|---|---|
| [Release](https://github.com/E4-Python/video-analyzer-yolo-dist/releases) | wheel·설치 스크립트·`SHA256SUMS`(판 고정 설치) |
| [config.example.yaml](https://github.com/E4-Python/video-analyzer-yolo-dist/raw/main/config.example.yaml) | 예시 설정 |

## 안내

- 소스는 비공개입니다. 이 저장소는 배포 파일만 올리며 이슈·위키는 쓰지 않습니다.
- 이 저장소의 파일(Release 와 main 브랜치)은 소스 저장소의 정식판 릴리스에서 자동으로 반영되므로 직접 커밋하지 마세요.
  main 은 새 판의 설치 시험을 통과한 뒤에만 바뀝니다.
- MIT 라이선스(배포된 wheel·설치 스크립트 대상, [LICENSE](LICENSE)). 소스 저장소는 비공개입니다.
