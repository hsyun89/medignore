<h1><img src="./img/logo.png" alt="medignore"></h1>

A web service that tells you whether the drugs you take need caution for pregnant women, the elderly or young children.
Search by drug name, or upload a photo of your prescription and it finds the drugs with OCR.
Built by a team of four (Sajamae) at a 2019 hackathon, where it won an **Excellence Award**.

![Search screen](img/medignore_main.JPG)

## Features

- **Drug name search**: Instant search over about 50,000 drug names (Vue). You can pick several and view them together.
- **Search by prescription photo**: Drop in a prescription image and Kakao Vision OCR reads the text; only the 9-digit drug codes are picked out and turned into drug names.
- **Warnings**: For each selected drug, tabs show pregnancy contraindications, elderly cautions and age (young child) cautions. If none apply, it shows "이상없음" (no issues).

![Results screen](img/medignore_result.JPG)

## Data

We downloaded the Ministry of Food and Drug Safety's DUR (Drug Utilization Review) data as CSV and converted it to JSON (`file/csvToJson.py`).

| File | Contents |
|---|---|
| `durItems.json` | Drug names and codes (about 50,000) |
| `durProhibit1.json` | Pregnancy contraindications (about 9,600) |
| `durProhibit2.json` | Elderly cautions |
| `durProhibit3.json` | Age cautions (about 2,600) |

The JSON files are in `HACKATHON/medignore/static/medignore/json/`.

## Tech

| Part | Used |
|---|---|
| Back end | Python 3.7, Django 2.2, SQLite |
| Front end | Vue.js, Bootstrap 4, jQuery File Upload |
| External API | Kakao Vision OCR (detect text regions → recognize text) |

## Where the code is

| File | Contents |
|---|---|
| `HACKATHON/medignore/views.py` | Prescription upload, OCR call, drug code extraction, results page |
| `HACKATHON/medignore/jsonParser.py` | Drug code → drug name, drug name → warnings |
| `HACKATHON/medignore/templates/medignore/search.html` | Search page (Vue) |

## Running it

```bash
cd HACKATHON
python -m venv venv
source venv/Scripts/activate   # on macOS/Linux: venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
```

Create `HACKATHON/.env` with your Kakao REST API key, then start the server.

```
KAKAO_KEY=your_Kakao_REST_API_key
```

For deployment, also set the environment variable `DJANGO_SECRET_KEY` (a development default is used if it is missing).

```bash
python manage.py runserver
```

The Heroku deployment is in [medignore-heroku](https://github.com/hsyun89/medignore-heroku).
