# 판서노트

판서 사진을 OpenCV로 전처리하고 PaddleOCR로 문자를 추출한 뒤, Gemini로 정리·요약하는 Flask 웹 프로그램입니다.

## 주요 개선 사항

- **사진 업로드** — 파일 선택, 카메라 촬영, 드래그 앤 드롭으로 최대 5장을 올릴 수 있습니다. 사진을 선택하면 칠판 아이콘이 파란색으로 채워지고, 선택한 사진 수와 파일명이 표시됩니다.
- **반응형 화면·스크롤 개선** — 화면 크기에 따라 레이아웃을 조정하고, 긴 페이지에서 스크롤 진행 표시와 콘텐츠 진입 효과를 적용해 탐색을 돕습니다.
- **Gemini 정리·요약** — 읽힌 판서를 주제별로 정리하고, 주제가 분명하면 관련 개념 풀이를 덧붙입니다. 핵심 요약에는 판서에서 확인된 내용만 담고, 처리 안내는 구분선 아래에 작은 회색 글씨로 표시합니다.
- **PDF 저장** — 결과 화면의 「PDF로 저장」 버튼으로 원본·보정 사진과 정리·요약 내용을 PDF 파일 하나로 내려받을 수 있습니다. 수식과 표도 화면에 보이는 그대로 저장됩니다.
- **Docker Compose 실행** — 앱과 의존성을 Docker Compose로 실행할 수 있도록 구성했습니다.

## 개발 과정에서 해결한 문제

- **칠판 경계 자동 감지 한계** — 사진에서 칠판 테두리를 찾지 못하거나 감지 결과가 불확실하면 원근 보정 영역이 잘못 잡힐 수 있었습니다. 이 경우 사진 위에서 네 모서리를 직접 조정하거나 보정을 건너뛸 수 있도록 했습니다.
- **보정 경계 주변 글자 누락** — 보정된 칠판 영역만 OCR하면 경계에 걸친 글자나 영역 밖 판서가 빠질 수 있었습니다. 보정 이미지와 원본 사진의 보정 영역 바깥을 함께 OCR해 누락을 줄였습니다.
- **OCR 오인식 수정의 번거로움** — 잘못 인식된 글자를 고치기 위해 사진을 다시 올리는 대신, 결과 화면에서 텍스트를 수정하고 해당 사진의 요약만 다시 생성할 수 있도록 했습니다.
- **Gemini 요약 요청 실패** — API 시간 초과나 `503` 오류로 요약이 실패할 수 있어 한 번 자동 재시도하도록 했습니다. 재시도도 실패하면 요약 오류를 안내하되 OCR 결과는 계속 확인할 수 있습니다.
- **여러 번 처리한 결과 확인** — 새 사진을 처리할 때 이전 결과를 놓치지 않도록 제출별 결과 책갈피를 만들고, 처리 중인 결과도 구분해 표시했습니다.
- **업로드 오류와 중복 제출** — 지원하지 않는 형식이나 용량 초과 파일을 서버에서 검증하고, 처리 중에는 제출 버튼을 잠가 중복 요청을 막으며 오류 원인을 안내하도록 했습니다.
- **Docker 빌드와 실행 확인** — 로컬 가상환경이 빌드 컨텍스트에 포함되지 않도록 제외했습니다. 컨테이너 상태를 확인하는 헬스체크를 추가하고, 업로드 파일과 OCR 모델 캐시는 볼륨에 보존하도록 구성했습니다.

## 실행

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe src/app.py
```

Linux:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python src/app.py
```

브라우저에서 http://localhost:5001 에 접속합니다. 최초 OCR 실행 시 모델을 내려받습니다.

### Docker 실행

Windows에서 Docker Desktop을 설치하고 실행한 뒤 프로젝트 루트에서 다음을 실행합니다.

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
# Gemini 요약을 사용하려면 .env에 GEMINI_API_KEY를 입력합니다.
docker compose up --build --detach --wait
docker compose ps
```

macOS·Linux에서는 다음을 실행합니다.

```bash
[ -f .env ] || cp .env.example .env
docker compose up --build --detach --wait
docker compose ps
```

> PaddlePaddle은 ARM용 Linux 패키지를 제공하지 않아 `linux/amd64` 이미지로 빌드합니다. Apple Silicon Mac에서는 에뮬레이션으로 실행되므로 처리 속도가 조금 느릴 수 있습니다.

`docker compose ps`에서 `pansernote`의 상태가 `healthy`로 표시되면 브라우저에서 http://localhost:5001 에 접속합니다. 시작에 실패하면 `docker compose logs --tail 100 pansernote`로 로그를 확인합니다.

```powershell
docker compose logs -f
docker compose down
```

### Gemini 요약 설정

[Google AI Studio](https://aistudio.google.com/app/apikey)에서 API 키를 발급받고, `.env.example`을 `.env`로 복사한 뒤 `GEMINI_API_KEY`에 키를 넣습니다. `GEMINI_MODEL`을 비워두면 `gemini-3.5-flash-lite`를 사용합니다. `.env`는 Git에서 제외됩니다.

```bash
cp .env.example .env
```

## 파일 구성

```text
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example            # Gemini 설정 예시
└── src/
    ├── app.py              # 업로드 처리 및 전처리·OCR·요약 연결
    ├── preprocess.py       # OpenCV 전처리, 칠판 검출, 원근 보정
    ├── ocr.py              # PaddleOCR 문자 추출
    ├── summarize.py        # Gemini 요약
    ├── templates/index.html
    └── static/
        ├── style.css
        ├── render.js            # 마크다운, 수식(KaTeX) 표시
        ├── board-adjustment.js  # 칠판 모서리 수동 조정
        ├── ocr-edit.js          # OCR 텍스트 수정과 재요약
        ├── pdf-export.js        # 결과 PDF 저장
        └── interactions.js      # 화면 스크롤 효과
```

업로드 이미지는 실행 중 생성되는 `src/static/uploads/`에 저장되며 Git에서 제외합니다.

## 전처리 연결

```python
from preprocess import preprocess_image

processed = preprocess_image(image)
# 자동 원근 보정이 필요한 경우
processed = preprocess_image(image, perspective=True)
```

입력과 출력은 `uint8` BGR 3채널 배열입니다. 기본 처리는 최대 변 2800픽셀 제한, 어두운 배경 반전, 원본 색과 획을 유지하는 약한 밝기 보정입니다. 원근·기울기 보정은 선택 기능이며, 함수로 직접 호출할 때 경계를 찾지 못하면 원근 보정 없이 반환합니다. 가로세로 비율은 카메라 가정에 따른 추정값입니다.

사진 한 장을 OCR 없이 처리하려면:

```powershell
.\.venv\Scripts\python.exe src/preprocess.py input.jpg preprocess_output/processed.png --perspective
```

옵션은 `src/preprocess.py --help`에서 확인합니다. 출력은 처리된 이미지 한 장이며, OCR 비교 보고서나 중간 이미지는 생성하지 않습니다.

## 사용한 오픈소스

- [OpenCV](https://github.com/opencv/opencv) — Apache 2.0
- [PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) — Apache 2.0
- [Flask](https://github.com/pallets/flask) — BSD-3-Clause
- [KaTeX](https://github.com/KaTeX/KaTeX) — MIT
- [marked](https://github.com/markedjs/marked) — MIT
- [DOMPurify](https://github.com/cure53/DOMPurify) — Apache 2.0 또는 MPL 2.0
- [html2pdf.js](https://github.com/eKoopmans/html2pdf.js) — MIT

웹 업로드에서는 자동 원근 보정을 기본으로 시도합니다. 칠판 경계를 찾지 못한 사진이 있으면 네 모서리를 직접 맞출지, 보정 없이 진행할지 선택할 수 있습니다. `preprocess_image(image)`를 직접 호출할 때는 `perspective=True`를 지정해야 원근 보정이 활성화됩니다.

## 외부 API

- [Gemini API](https://ai.google.dev/) — OCR로 인식한 텍스트를 정리·요약합니다. 텍스트가 Google 서버로 전송됩니다.

## 라이선스

[MIT License](LICENSE)
