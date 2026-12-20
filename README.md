<h1><img src="./img/logo.png" alt="medignore"></h1>

먹고 있는 약이 임부·노인·유아에게 주의할 약인지 알려 주는 웹 서비스입니다.
약 이름을 검색하거나, 처방전 사진을 올리면 OCR로 약을 찾아 줍니다.
2019년 해커톤에서 4인 팀(사자매)으로 만들었고 **우수상**을 받았습니다.

![검색 화면](img/medignore_main.JPG)

## 기능

- **약 이름 검색**: 의약품 약 5만 개 이름에서 바로 찾아 줍니다(Vue). 여러 개를 골라 한 번에 볼 수 있습니다.
- **처방전 사진으로 찾기**: 처방전 이미지를 끌어다 놓으면 카카오 Vision OCR로 글자를 읽고, 그중 9자리 약품 코드만 골라 약 이름으로 바꿉니다.
- **주의사항 보기**: 고른 약마다 임부 금기, 노인 주의, 연령(유아) 주의 내용을 탭으로 보여 줍니다. 해당 없으면 "이상없음"으로 표시합니다.

![결과 화면](img/medignore_result.JPG)

## 데이터

식품의약품안전처의 DUR(의약품 안심 사용) 정보를 CSV로 받아 JSON으로 바꿔 썼습니다(`file/csvToJson.py`).

| 파일 | 내용 |
|---|---|
| `durItems.json` | 약 이름과 약품 코드 (약 5만 건) |
| `durProhibit1.json` | 임부 금기 (약 9,600건) |
| `durProhibit2.json` | 노인 주의 |
| `durProhibit3.json` | 연령 주의 (약 2,600건) |

JSON은 `HACKATHON/medignore/static/medignore/json/`에 있습니다.

## 기술

| 부분 | 사용한 것 |
|---|---|
| 백엔드 | Python 3.7, Django 2.2, SQLite |
| 프론트 | Vue.js, Bootstrap 4, jQuery File Upload |
| 외부 API | 카카오 Vision OCR (글자 위치 찾기 → 글자 읽기) |

## 코드 위치

| 파일 | 내용 |
|---|---|
| `HACKATHON/medignore/views.py` | 처방전 업로드, OCR 호출, 약품 코드 추출, 결과 화면 |
| `HACKATHON/medignore/jsonParser.py` | 약품 코드 → 약 이름, 약 이름 → 주의사항 찾기 |
| `HACKATHON/medignore/templates/medignore/search.html` | 검색 화면(Vue) |

## 실행하려면

```bash
cd HACKATHON
python -m venv venv
source venv/Scripts/activate   # macOS·Linux는 venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
```

`HACKATHON/.env` 파일을 만들고 카카오 REST API 키를 넣은 뒤 서버를 켭니다.

```
KAKAO_KEY=카카오_REST_API_키
```

배포할 때는 환경 변수 `DJANGO_SECRET_KEY`도 정합니다(없으면 개발용 기본값을 씁니다).

```bash
python manage.py runserver
```

Heroku 배포본은 [medignore-heroku](https://github.com/hsyun89/medignore-heroku)에 있습니다.
