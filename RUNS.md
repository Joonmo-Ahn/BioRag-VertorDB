# 수집 기록

받을 때마다 스크립트가 마지막에 출력한 한 줄을 표 맨 아래에 붙여 넣고 커밋한다. 자세한 기록(시작·종료 시각, 라이선스 분포, 제외 건수, 스크립트 버전)은 `/hdd_2/bio-data/logs/`의 JSON에 있다.

- 마지막 정리: 2026-12-17 11:00(KST). 팀 페이지 '수집 기록'과 단계 체크(진행 상황)를 합쳐 정리했다. 1차는 모두 끝났고 2차 증분 다운로드를 시작한다.
- 용량 단위: 스크립트 출력의 `GB`와 `du -sh`의 `G`는 모두 1024 기준(GiB)이다.
- 저장 위치: `/hdd_2/bio-data` (서버 server179-96)

## 요약 — 1차(코퍼스 v1) 완료 (2026-12-17 기준)

| 소스 | 담당(실행) | 상태 | 파일 수 | 용량 | 저장 경로 |
|---|---|---|---|---|---|
| PMC 메타데이터 | 담당 1 (lucia) | 완료(10-26) | 9,447,831 | 37 G | `/hdd_2/bio-data/raw/pmc/metadata` |
| PMC 등급 판정 | 담당 1 (lucia) | 완료(10-27) | 판정 9,127,795편, A 등급 5,366,256편 | - | `/hdd_2/bio-data/filtered/pmc_docs.csv` |
| PMC A 등급 본문(xml) | 담당 1 (lucia) | 완료(10-29 실행, 11-01 기록), 실패 15,692개 | 5,350,364 | 591.9 GB | `/hdd_2/bio-data/raw/pmc` |
| PubMed 기준본 | 담당 2 (hyungil) | 완료(10-19) | 1,334 | 50.5 GB | `/hdd_2/bio-data/raw/pubmed/baseline` |
| PubMed 갱신본 | 담당 2 (hyungil) | 완료(10-19, pubmed26n1687까지) | 353 | 19.4 GB | `/hdd_2/bio-data/raw/pubmed/updatefiles` |
| openFDA 의약품 라벨 | 담당 3 (lucia) | 완료(10-19, export_date 2026-10-16) | 14 | 1.6 GB | `/hdd_2/bio-data/raw/openfda` |
| ClinicalTrials.gov | 담당 3 (lucia) | 완료(10-19) | 608쪽(연구 607,349건) | 2.0 GB | `/hdd_2/bio-data/raw/ctgov` |
| OpenAlex 스냅샷 JSONL | 담당 1 선택 단계 (jmahn) | 완료(10-23) | 3,131 | 704 G | `/hdd_2/bio-data/raw/openalex/data/jsonl` |

- 1차 합계: 약 1,406.4 GiB(약 1.41 TiB). PMC 628.9(메타데이터 37 + 본문 591.9) + PubMed 69.9 + openFDA 1.6 + ClinicalTrials.gov 2.0 + OpenAlex 704.
- PMC A 등급 5,366,256편 = 새로 받은 5,350,364 + 표본으로 이미 있던 200 + 실패 15,692. 실패분은 2차의 4-5에서 다시 받는다.
- PMC 본문은 XML만 받았다(`--formats xml`). 처음 추정 1.1 TB(XML+평문)보다 작다.
- 저장 경로는 스크립트 기본 경로다. 실제 폴더와 다르면 실제 경로로 고친다.

## 단계 진행 (팀 페이지 체크 기준)

| 담당 | 담당자 | 진행 | 체크한 단계(체크한 사람, 날짜) |
|---|---|---|---|
| 담당 1 PMC·OpenAlex | lucia(1-1·1-7은 jmahn) | 7/7 | 1-1 표본(jmahn, 10-19) · 1-2 AWS CLI(lucia, 10-21) · 1-3 동시 요청 수(lucia, 10-21) · 1-4 메타데이터 전체(lucia, 10-21 시작, 10-26 완료) · 1-5 등급 판정(lucia, 10-27) · 1-6 A 등급 본문(lucia, 11-01) · 1-7 OpenAlex(jmahn, 10-23) |
| 담당 2 PubMed | hyungil | 5/5 | 2-1 ~ 2-5 (hyungil, 10-19) |
| 담당 3 openFDA·ClinicalTrials.gov | lucia | 5/5 | 3-1 ~ 3-5 (lucia, 10-19) |
| 담당 4 PMC 증분(2차) | 미정 | 0/5 | 절차는 [docs/round2.md](docs/round2.md) |
| 담당 5 PubMed·openFDA·ClinicalTrials.gov·OpenAlex 확인(2차) | 미정 | 0/5 | 절차는 [docs/round2.md](docs/round2.md) |

## 다운로드 기록

| 날짜 | 소스 | 범위 | 새로 받은 파일 수 | 용량 | 담당 | 비고 |
|---|---|---|---|---|---|---|
| 2026-10-19 | PMC 표본 | 메타데이터 2,000건 판정 · A 등급 본문 200편 | - | - | jmahn | 팀 페이지 1-1. 스크립트 기록 줄을 붙이지 않았다. 파일 수·용량은 `/hdd_2/bio-data/logs/`의 pmc JSON에서 옮겨 적는다 |
| 2026-10-19 | openFDA 전체 drug/label | 조각 14/14개 (export_date 2026-10-16) | 13 | 1.6 GB | lucia | 이미 있던 파일 1개 건너뜀 |
| 2026-10-19 | ClinicalTrials.gov 표본 | 1,000건 1쪽 | 1 | 3.3 MB | lucia | 전체 607,349건 중 1,000건 |
| 2026-10-19 | ClinicalTrials.gov 전체 | pageSize 1,000 | 608 | 2.0 GB | lucia | 누적 607,349건 / totalCount 607,349 |
| 2026-10-19 | PubMed 표본 | 기준본 pubmed26n0001.xml.gz | 1 | 18.8 MB | hyungil | 레코드 30,000 · 초록 15,377 · 전체 추정 약 24.5GB(×1,334) |
| 2026-10-19 | PubMed 기준본 | pubmed26n0001.xml.gz~pubmed26n1334.xml.gz (1,334개) | 1,333 | 50.5 GB | hyungil | 이미 있던 파일 1개 건너뜀(2-1 표본) · MD5 실패 0 · 가이드 추정(27~36GB)보다 큼 |
| 2026-10-19 | PubMed 갱신본 | pubmed26n1335.xml.gz~pubmed26n1687.xml.gz (353개) | 353 | 19.4 GB | hyungil | MD5 실패 0 · 적용은 번호 순서대로 |
| 2026-10-21 | PMC 메타데이터(aws s3 sync) 시작 | metadata/ 전체 | - | - | lucia | 10-21 18:00 시작 · 10-22 저녁 3,516,919개(초당 약 40개) |
| 2026-10-23 | OpenAlex 스냅샷 JSONL(aws s3 sync) | data/jsonl 전체 | 3,131 | 704G | jmahn | 로그 없음, dryrun 0으로 완료 확인 |
| 2026-10-26 | PMC 메타데이터(aws s3 sync) | metadata/ 전체 | 9,447,831 | 37G | lucia | 오류 없이 완료. 권한 문제로 재실행 1회 |
| 2026-10-27 | PMC 등급 판정 | 받아 둔 메타데이터 전체 | 9,127,795 | 0 B | lucia | A 등급 5,366,256/9,127,795편 |
| 2026-10-29 | PMC 본문 | A 등급 전체 · xml | 5,350,364 | 591.9 GB | lucia | 실패 15,692개(다시 실행 필요) · 이미 있던 파일 200개 건너뜀 · 팀 페이지 기록일 11-01 |

## 2차 증분 다운로드 기록 (기준일 2026-12-17)

절차는 [docs/round2.md](docs/round2.md)에 있다. 받을 때마다 아래 표 맨 아래에 한 줄을 더한다.

| 날짜 | 소스 | 범위 | 새로 받은 파일 수 | 용량 | 담당 | 비고 |
|---|---|---|---|---|---|---|

## 계정·키 발급 기록

키 값은 여기에 적지 않는다. 각자 보관한다.

| 날짜 | 대상 | 단계 | 담당 | 비고 |
|---|---|---|---|---|
| 2026-10-19 | NCBI API 키 | 2-5 API 키 발급 · tool·email 등록 | hyungil | 키 발급 완료 · tool·email 등록 완료(2026-10-20 NCBI 회신) |
| 2026-10-19 | OpenAlex API 키 | 2-4 무료 API 키 신청 | hyungil | 발급 완료 · 무료 키 하루 US$1 한도 |
| 2026-10-21~22 | AWS IAM 사용자 · CLI 프로필 | 연습용 | jmahn | 프로필 `aws-ajm` 설정, `aws sts get-caller-identity` 확인. 1차 다운로드는 `--no-sign-request`로 받아 키를 쓰지 않았다 |
