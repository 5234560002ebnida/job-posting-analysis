# 로그 데이터 (저장소에 포함하지 않음)

2022~2023년 사용자 행동 로그는 약 1,620만 건으로 용량이 커서 저장소에 넣지 않았습니다. URL별 의미는 `docs/log_spec.pdf`에 있습니다.

| 파일 | 만드는 곳 | 사용하는 곳 |
|---|---|---|
| `log_2022.csv`, `log_2023.csv` | 원본 | `01_preprocessing/log.ipynb` |
| `log_2022_전처리.csv`, `log_2023_전처리.csv` | 로그 전처리 | `02_integration/log_application_match.ipynb`, `03_analysis.ipynb` 6.2장 |
| `pre_application_logs.csv` | `log_application_match.ipynb` | `03_analysis.ipynb` 4.2장 |

파일을 이 폴더에 넣으면 분석 노트북의 로그 셀이 실행됩니다.
