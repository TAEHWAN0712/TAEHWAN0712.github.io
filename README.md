# S&P 500은 예측할 수 있을까? 76년 데이터로 본 수익률과 변동성

20232885 안태환, 20231494 조준상

AI and Data Analysis Practice 파이널 튜토리얼

- 사이트: https://taehwan0712.github.io/
- 튜토리얼(HTML): https://taehwan0712.github.io/sp500_tutorial.html
- 노트북: [sp500_tutorial.ipynb](sp500_tutorial.ipynb)
- 데이터: [data](data)

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 사이트 첫 화면 (튜토리얼, 노트북, 데이터 링크) |
| `sp500_tutorial.ipynb` | 튜토리얼 노트북 (실행 결과 포함) |
| `sp500_tutorial.html` | 노트북을 nbconvert로 변환한 HTML |
| `data/sp500_daily.csv` | S&P 500(^GSPC) 일별 데이터, Yahoo Finance, 1950~2025년 |
| `data/VIXCLS.csv` | VIX 일별 값, FRED |
| `data/FEDFUNDS.csv` | 미국 기준금리 월별 값, FRED |
| `data/sp500_clean.csv` | 노트북 3.3절에서 만든 분석용 표 |

## 실행 방법

```
python3 -m pip install yfinance pandas numpy matplotlib seaborn scipy scikit-learn requests
jupyter notebook sp500_tutorial.ipynb
```

data 폴더가 노트북 옆에 있으면 저장된 CSV를 읽기 때문에 인터넷 연결 없이 실행된다.
