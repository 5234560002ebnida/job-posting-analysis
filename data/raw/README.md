# 원본 데이터 (저장소에 포함하지 않음)

전처리 노트북(`notebooks/01_preprocessing/`)을 처음부터 실행하려면 이 폴더에 원본 CSV를 넣으세요. 테이블과 컬럼 설명은 `docs/data_spec.xlsx`에 있습니다.

| 파일 | 내용 | 사용하는 노트북 |
|---|---|---|
| `job.csv`, `jobaddress.csv`, `jobbookmark.csv` | 공고, 공고 주소, 공고 북마크 | `job.ipynb` |
| `Application.csv` | 지원 기록 | `application.ipynb` |
| `company.csv` | 기업 정보 | `company.ipynb` |
| `companyaddress.csv` | 기업 주소 | `company_address.ipynb` |
| `companyfund.csv` | 기업 투자 이력 | `company_fund.ipynb` |
| `address_prefixes.csv` | 주소 접두어 참고표 | `company_fund_merge.ipynb` |

정제 결과는 이미 `data/processed/`에 있으므로, 원본 없이도 통합·분석 단계는 실행할 수 있습니다.
