# 📋 채용공고 속성별 북마크·지원 차이 분석

채용 플랫폼의 공고·지원·북마크·기업 데이터와 2022~2023년 로그를 분석해, **어떤 공고 조건이 지원자 유입과 관련되는지** 확인하고 이를 바탕으로 **공고 게시 전 점검 가이드와 플랫폼 개선안**을 제안한 팀 프로젝트(5인)입니다.

- **데이터**: 공고 142,649건, 지원 296,001건, 북마크 401,311건, 기업 41,659곳 (2013~2024) + 로그 약 1,620만 건 (2022~2023)
- **방법**: Welch t-test, Mann-Whitney U, χ² 검정, OLS·음이항 회귀(기업 단위 군집 보정), 로그–지원 매칭
- **결과물**: [분석 보고서](docs/report.pdf) · [발표자료](docs/presentation.pdf)

## 내 역할

- **전처리**: 지원(application)·공고(job)·기업(company) 원본 데이터 정제
- **분석 노트북 재구성**: 최종 노트북을 보고서 장 순서(3장 → 6장)로 다시 짜서, 보고서의 모든 숫자와 차트가 노트북 하나에서 재현되게 만듦
- **결과 검증**: 재현 과정에서 보고서 오류를 찾아 수정 (북마크 기준 효과 크기가 지원 기준 표에 섞인 문제, 서로 다른 음이항 회귀 설정이 섞인 5장 표)
- **다중비교 기준 정리**: 직무별 회귀에서 표본이 적은 직무를 제외하고 Bonferroni 기준을 다시 잡았으며, Holm 보정과 결과를 비교

## 핵심 결과

| 질문 | 결과 |
|---|---|
| **어떤 공고 조건에서 지원이 많을까?** | 원격근무 가능 공고는 직무·규모·상시채용·연도를 통제해도 지원 수 **+27.6%**. 경력 유형을 1개로 제한한 공고는 **−43.0%** (2개와 3개 유형은 차이 없음). 연봉 공개는 분석 방식에 따라 결과가 달라 판단 보류 |
| **모든 직무에 같은 기준을 적용해도 될까?** | 아니다. 원격근무 효과는 SW개발·디자인·마케팅·기획/PM에서만 유의했고, 1개 유형 제한의 손해는 기획/PM(−63.3%)·SW개발(−50.7%)에서 가장 컸다 |
| **어느 기업부터 적용할까?** | 11~200명 기업. 전체 공고의 43%인데 원격근무·경력 조건을 모두 놓친 공고가 56.2%(34,865건)다 |
| **안내는 언제 할까?** | 게시 전. 30일 공고는 게시 첫 3일에 지원의 **27.23%**가 몰린다 |

![직무별 원격근무 효과](outputs/figures/jobfield_remote.png)

**제안** — 기업용 게시 전 체크리스트(경력 유형·원격근무·직무별 핵심 정보·누락 점검) → 직무·경력 유형별 맞춤 추천과 간편 지원 실험 → 게시 후 72시간 노출 부스팅 A/B 테스트 순으로 단계적으로 검증.

## 데이터 흐름

```
원본 CSV (data/raw, 미포함)
 ├─ job / jobaddress / jobbookmark ──► 01_preprocessing/job.ipynb ──────────► job·jobaddress·jobbookmark_processed.csv
 ├─ Application ────────────────────► 01_preprocessing/application.ipynb ──► application.csv
 ├─ company / companyaddress / fund ─► 01_preprocessing/company*.ipynb ─────► company_clean, companyaddress_clean2,
 │                                                                            companyfund_clean, merged_fund_KRW_USD_no_average.csv
 └─ log_2022 / log_2023 (data/logs, 미포함) ► 01_preprocessing/log.ipynb
                                    │
                                    ▼
 02_integration/integrated_job.ipynb          ──► integrated_job.csv         (공고 1건 = 1행)
 02_integration/integrated_application.ipynb  ──► integrated_application.csv (지원 1건 = 1행)
 02_integration/log_application_match.ipynb   ──► pre_application_logs.csv   (지원 직전 로그)
                                    │
                                    ▼
 03_analysis.ipynb  (보고서 3~6장 순서)
```

## 폴더 구조

```
.
├── notebooks/
│   ├── 01_preprocessing/   # 원본 → 정제 (공고·지원·기업·투자·주소·로그)
│   ├── 02_integration/     # 정제 → 통합 테이블, 지원–로그 매칭
│   └── 03_analysis.ipynb   # 최종 분석 (실행 결과 포함)
├── data/
│   ├── raw/                # 원본 CSV 자리 (미포함, README 참고)
│   ├── processed/          # 정제·통합 데이터
│   └── logs/               # 로그 데이터 자리 (미포함, 용량 문제)
├── outputs/figures/        # 분석 그래프
└── docs/
    ├── report.pdf          # 분석 보고서
    ├── presentation.pdf    # 발표자료
    ├── data_spec.xlsx      # 테이블 명세서
    └── log_spec.pdf        # 로그 URL 명세서
```

## 실행 방법

```bash
pip install -r requirements.txt

# 1) 지원 기준 통합 테이블 만들기 (용량이 100MB를 넘어 저장소에 포함하지 않음)
jupyter nbconvert --to notebook --execute notebooks/02_integration/integrated_application.ipynb

# 2) 분석 노트북 열기
jupyter notebook notebooks/03_analysis.ipynb
```

- `data/processed/`에 정제 데이터와 `integrated_job.csv`가 들어 있어, 위 두 단계만으로 분석을 다시 실행할 수 있습니다.
- 로그 기반 분석(4.2장 지원 전 탐색 행동, 6.2장 로그 요청량)은 원본 로그가 커서 저장소에 넣지 않았습니다. `data/logs/`에 파일을 넣으면 해당 셀이 실행되고, 없으면 건너뜁니다. 결과는 [보고서](docs/report.pdf) 4.2장·6.2장에 있습니다.

## 참고

- 노트북을 다시 실행한 값은 보고서와 대부분 같지만, 일부는 보고서 작성 이후 코드가 정리되면서 소폭 다릅니다. 예: 5.4장 기대효과 추정(보고서 +21,715건 / 노트북 +22,335건), 4.2장 지원 전 비북마크 비율(보고서 91.3% / 노트북 91.4%). 결론의 방향은 같습니다.
- 관찰 데이터 분석이라 인과관계를 증명한 것은 아니며, 한계는 보고서 8장에 정리했습니다.

## 데이터 안내

원본 데이터와 원본에서 만든 정제 데이터(고객·지원자 단위 CSV)는 교육 과정에서 제공받은 자료라 저장소에 포함하지 않았습니다. 그래프, 모델 비교표, 요약 결과는 `outputs/`와 `docs/`에서 확인할 수 있고, 노트북에는 실행 결과가 함께 저장되어 있습니다.
