우선 폴더 구조입니다.

`├── data`
`|   ├── test    # test 이미지 .jpg 파일들이 들어있는 폴더`
`|   └── train   # train 이미지 .jpg 파일들이 들어있는 폴더`
`|   ├── meta.csv`
`|   ├── sample_submission.csv`
`|   └── train.csv`
`└── src`
    `├── data.py`
    `├── inference.py (아직 업로드 전)`
    `└── test.py`

data 폴더와 같은 위치에 src 폴더를 생성하고 그 안에 data.py 와 test.py 를 넣어주세요.

data.py 에는 전처리 관련 로직이 포함되어 있습니다.
test.py 에는 inference 하기 전, data/train 에 있는 이미지 전체를 바탕으로 추론을 진행 후, 결과를 확인하도록 분석하는 로직이 담겨 있습니다.
inference.py 에는 test.py 와 같이 작동하여 data/test 에 있는 이미지를 바탕으로 추론을 진행 후, pred.csv 파일을 생성합니다.

data.py 를 실행시키면 src 폴더 안에 images 라는 폴더가 생성되고 전처리후 변환된 이미지들이 각각 test, train 폴더안에 저장됩니다.
test.py 파일을 실행시키면 같은 공간에 결과분석을 위한 png 파일이 생성됩니다.(별도의 로그파일은 없습니다)

실행 전, 몇가지 환경을 설정해야 합니다.

pip install --no-cache-dir --force-reinstall scikit-learn
위처럼 넘파이와 판다스의 버젼을 VLM 에 맞춰 검증된 버젼으로 만들어줘야 합니다. (콘다를 쓰시는 분들은 콘다를 활용해 해당 버젼을 설치하시기 바랍니다.)

pip install "transformers>=4.41.0" accelerate bitsandbytes
트랜스포머를 설치하되, 양자화를 위해 bitsandbytes 사용이 가능하도록 설치합니다.

pip install opencv-python open_clip_torch
clip 을 활용하기 위해 설치합니다.

yml 파일이 아닌 이곳에 설치방법을 나열한 것은 필요한 것들에 대한 설명을 하고자입니다.
=================================

data.py 실행을 위해 프롬프트 위치를 src 폴더로 이동한 후 아래 명령을 통해 실행합니다.
python data.py --project_root "." --size 672

마찬가지로 test.py 실행을 위해 src 폴더로 이동 후 아래 명령을 통해 실행합니다.
python test.py --project_root "."

