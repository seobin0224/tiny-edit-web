# Tiny-Edit-Guard 웹 데모 (배포용)

Tiny-Edit-Guard 모델로 이미지의 AI 편집 여부와 편집 영역을 보여주는 웹 데모입니다.
학습 코드는 원래 레포에 있고, 이 레포에는 **Vercel 배포에 필요한 파일만** 들어 있습니다.
서버는 torch 없이 onnxruntime 으로 추론합니다 (Vercel Hobby 의 함수 용량 한도 500MB 때문).

```
app.py              Flask 서버 (Vercel 이 전역 `app` 을 자동 인식)
requirements.txt    서버 의존성 (onnxruntime, flask, ...)
vercel.json         함수 최대 실행 시간
.python-version     Python 3.12
templates/, static/ 화면 (static/examples/ 에 jpg/png 를 넣으면 예시 이미지로 표시)
```

## 1. 모델 준비 (원래 레포, 학습 PC에서)

```bash
pip install onnx onnxruntime
python export_onnx.py --checkpoint runs/patch_topk_s0/best.pt --out weights/model.onnx
```

변환 후 PyTorch 와 결과가 같은지 자동으로 확인합니다. 파일 크기는 약 90MB 입니다.

## 2. 모델 올리기 (둘 중 하나)

**A. Hugging Face Hub (GitHub 웹 업로드만 쓸 때)** — GitHub 웹 업로드는 25MB 까지라 모델을 못 올립니다.
1. huggingface.co → New Model → Private 로 생성 → Files → Upload files 로 `model.onnx` 업로드
2. Settings → Access Tokens 에서 **Read** 토큰 생성
3. Vercel 환경변수: `TEG_HF_REPO` = `<HF아이디>/<레포이름>`, `HF_TOKEN` = 토큰

**B. 이 레포에 같이 커밋 (터미널 git 을 쓸 때)** — git push 는 100MB 까지 됩니다.
1. `weights/model.onnx` 로 넣고 `git add weights/model.onnx && git commit && git push`
2. Vercel 환경변수: `TEG_CHECKPOINT` = `weights/model.onnx`

## 3. Vercel

vercel.com/new 에서 이 레포를 Import → Flask 로 자동 인식 → 위 환경변수 입력 → Deploy.

| 환경변수 | 설명 |
|---|---|
| `TEG_HF_REPO` / `HF_TOKEN` | 2-A 방식 |
| `TEG_CHECKPOINT` | 2-B 방식 |
| `TEG_CLS_THRESHOLD` | 편집 판정 임계값 (기본 0.5, validation 에서 고른 값) |
| `TEG_MASK_THRESHOLD` | 마스크 임계값 (기본 0.5) |
| `TEG_DEMO` | `1` 이면 모델 없이 데모 모드 (화면 확인용) |

환경변수를 바꾼 뒤에는 Deployments → 최신 배포 → Redeploy 해야 반영됩니다.

## 참고

- 첫 접속(콜드 스타트)은 모델 다운로드·로드로 몇 초~수십 초 걸립니다. 이후 추론은 CPU 로 1~2초.
- 요청 크기 한도가 4.5MB 라서 4MB 를 넘는 이미지는 브라우저에서 긴 변 2048px 로 줄여서 보냅니다.
- 로컬 실행: `pip install -r requirements.txt && python app.py --checkpoint weights/model.onnx`
  (모델 없이 화면만: `python app.py --demo`) → http://127.0.0.1:7860
