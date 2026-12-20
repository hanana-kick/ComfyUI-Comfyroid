# ComfyUI-Comfyroid

[Comfyroid](https://github.com/hanana-kick/Comfyroid) Android 및 macOS 앱에서 ComfyUI 파일을 관리하고 앨범을 구성하는 서버 확장입니다. Comfyroid v1.4.0의 .song 가사 표시에는 확장 v1.3.0 이상이 필요합니다.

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

## 보관과 전체 삭제

- 앱 미리보기의 보관 버튼으로 파일을 서버의 `comfyroid_archive/input` 또는 `comfyroid_archive/output` 아래로 옮깁니다. ComfyUI 기본 디렉터리 기준이며 원래 하위 경로를 유지합니다. 보관 탭에서 복원할 수 있습니다. 같은 이름이 있으면 덮어쓰지 않습니다. 원본과 보관 폴더는 같은 파일시스템에 두세요.
- 보관 목록은 `GET /comfyroid/assets?type=archive`로 조회합니다. 파일은 `GET /comfyroid/archive`에 `type=archive`, `subfolder`, `filename`을 전달해 읽습니다. 이동은 `POST /comfyroid/transfer`에 `type`, `subfolder`, `filename`, `version`과 `"action":"archive"` 또는 `"action":"restore"`를 JSON으로 보냅니다.
- 생성됨과 가져옴 탭의 더보기 메뉴에서 각각 전체 삭제할 수 있습니다. 필터와 무관하게 해당 목록의 모든 파일을 영구 삭제합니다. 보관 파일, 숨김 파일, 미지원 형식, 생성 이력은 유지됩니다. 가져온 파일의 보관과 삭제는 서버에서 허용해야 합니다. 이 파일을 참조하는 워크플로우가 중단될 수 있습니다.
- `POST /comfyroid/delete-all`에는 `{"type":"output","confirm":"delete-all","count":3,"snapshot":"..."}`처럼 입력 또는 출력 목록의 전체 개수와 최신 `snapshot`을 보냅니다. 목록이 달라지면 HTTP 409를 반환합니다. 처리 도중 파일 변경이나 디스크 오류가 발생하면 이미 삭제한 파일은 복구되지 않습니다.
- 이 확장에는 자체 인증이 없습니다. 접속 가능한 사용자가 출력 전체를 삭제할 수 있으므로 신뢰하는 환경에서만 사용하세요.

환경 변수 대신 플러그인의 `__init__.py` 옆에 `comfyroid.local.json` 파일을 만들고 `{"allow_input_removal":true}`를 저장한 뒤 ComfyUI를 재시작해도 됩니다. 환경 변수가 지정돼 있으면 파일보다 우선하며, 기본값은 비활성입니다. 이 설정은 서버에 접속하는 모든 사용자에게 적용됩니다.

## .song 노래 패키지

ZIP 형식의 `.song` 파일은 애셋 한 개로 관리합니다. 미리보기는 `GET /comfyroid/song`에 `type`, `filename`, `subfolder`를 전달하면 내부 FLAC을 반환합니다. 재생 구간 요청을 지원하며 서버 디스크에 압축을 풀지 않습니다.

최상위에 패키지와 같은 이름의 FLAC이 있으면 우선 선택합니다. 이름이 다르면 최상위 FLAC이 하나일 때만 재생합니다. `raw/`와 `stems/` 등 하위 폴더는 제외합니다. 무압축 또는 Deflate 방식의 암호화되지 않은 FLAC을 최대 1 GiB까지 지원합니다.

다운로드, 보관, 복원, 삭제는 가사와 메타데이터를 포함한 패키지 전체에 적용됩니다. 전체 삭제 대상에도 `.song`이 포함됩니다.

### 노래 가사

`GET /comfyroid/song/lyrics`는 재생과 동일한 쿼리로 최상위 UTF-8 가사(최대 256 KiB)를 반환합니다. 곡명.lyrics.txt, lyrics.txt, 곡명.txt, LRC, metadata.json 등의 lyrics 또는 metadata.lyrics 순으로 확인합니다. 가사가 없으면 빈 텍스트를 반환합니다.

## 앨범용 파일 복사

`POST /comfyroid/album-asset`에 애셋 목록의 `type`, `filename`, `subfolder`, `version`을 보냅니다. HanaMusicAlbum이 읽을 수 있도록 .song은 output, PNG·JPG·JPEG·WebP는 input 아래의 ComfyroidAlbums 폴더에 복사합니다. 원본을 유지하며 해당 파일의 버전과 내용이 그대로면 이전 복사본을 재사용합니다. 반환값은 복사본의 type, subfolder, filename입니다. 복사본도 일반 애셋이므로 해당 위치를 전체 삭제하면 함께 삭제됩니다.

## 앨범 원본 자동 보관

ComfyUI-HanaMusic과 함께 설치하면 ComfyroidAlbum 노드를 사용할 수 있습니다. 맥 앱에서 자동 보관을 켠 실행 요청에만 이 노드를 사용합니다. 기존 HanaMusicAlbum 노드의 동작은 그대로 유지됩니다. 확장 업데이트 시 album.py도 함께 설치하고 ComfyUI를 재시작하세요.

완성본을 output/albums에 저장한 뒤 곡 수와 파일을 확인하고 선택한 원본을 comfyroid_archive/output/albums/앨범명에 모읍니다. 맥 앱에는 보관 아래 앨범명으로 표시됩니다. 기존 보관곡도 같은 폴더로 옮기며 같은 파일명이 있으면 번호를 붙입니다. 복사본과 원본의 내용이 일치할 때만 앨범 준비용 곡 복사본을 정리합니다. 커버 이미지는 이동하지 않습니다.

가져온 원본의 이동에는 입력 삭제 권한이 필요합니다. 보관과 원본 저장소는 하드 링크를 지원하는 동일 파일 시스템에 있어야 합니다. 이동에 실패해도 이미 생성된 앨범은 유지됩니다. 보관한 원본을 복원하면 output/albums/앨범명으로 돌아갑니다.
