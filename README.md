# ComfyUI-Comfyroid

[Comfyroid](https://github.com/hanana-kick/Comfyroid) 안드로이드 앱에서 ComfyUI 서버의 입력·출력 파일을 조회하고 관리하는 서버 확장입니다. Comfyroid **v1.1.0**과 호환됩니다. 워크플로우에 추가하는 노드는 없습니다. 앱 플로우 설정 저장에는 이 확장이 필요하지 않습니다.

> **설치 전 확인**
> 이 확장은 자체 인증을 제공하지 않습니다. 접속 가능한 사용자는 다른 사용자의 출력 파일도 삭제하거나 이름을 바꿀 수 있습니다. 신뢰할 수 있는 사용자만 접속하는 서버에서 사용하세요. 인터넷에 공개된 서버나 모든 출처에 CORS를 허용한 서버에는 설치하지 마세요. 삭제한 파일은 복구할 수 없으므로 필요한 파일은 미리 백업하세요.

## 설치

기존에 `custom_nodes/comfyroid_images`를 복사해 설치했다면 먼저 해당 폴더를 `custom_nodes` 밖으로 옮기세요. 같은 경로를 등록하는 두 버전이 동시에 로드되지 않게 해야 합니다.

ComfyUI 설치 폴더에서 다음 명령을 실행한 뒤 **ComfyUI를 재시작**하세요.

```bash
cd custom_nodes
git clone https://github.com/hanana-kick/ComfyUI-Comfyroid.git
```

별도의 Python 패키지 설치는 필요하지 않습니다. 브라우저에서 `http://서버주소:8188/comfyroid/assets?type=output`을 열면 `files` 목록이 표시됩니다. 파일이 없으면 `{"files":[]}`가 정상 응답입니다.

## 업데이트

ComfyUI 설치 폴더에서 실행한 뒤 서버를 재시작하세요.

```bash
cd custom_nodes/ComfyUI-Comfyroid
git pull --ff-only
```

## 파일 관리

- `GET /comfyroid/assets?type=output` 또는 `type=input`으로 목록을 조회합니다.
- `POST /comfyroid/asset`에 JSON으로 조회한 `type`, `filename`, `subfolder`, `version`과 작업을 보냅니다. 삭제는 `"delete":true`, 출력 파일 이름 변경은 `"new_name":"new.png"`를 사용합니다. 두 작업을 동시에 지정할 수 없습니다.
- 파일 버전이 달라지거나 이름이 충돌하면 HTTP 409를 반환합니다. 목록을 새로 조회하세요.
- 입력 파일 삭제는 기본적으로 꺼져 있습니다. 워크플로우 참조가 깨질 수 있습니다. 필요한 경우에만 ComfyUI 프로세스의 환경 변수에 `COMFYROID_DELETE_INPUTS=1`을 설정하고 재시작하세요.
- 실제 저장소 파일을 변경합니다. 생성 이력, 별도 색인, 실행 캐시, 워크플로우의 참조는 변경하지 않습니다.

## 테스트

저장소 루트에서 `python3 -B -m unittest discover -s tests -v`를 실행합니다. 테스트는 임시 디렉터리를 사용합니다.
