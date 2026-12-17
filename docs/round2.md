# 2차 증분 다운로드 (기준일 2026-12-17)

1차 다운로드를 받은 뒤 각 저장소에 새로 올라오거나 바뀐 데이터만 받는다. 담당자 두 명이 나눠서 한다. 1차 결과는 코퍼스 v1(2026-10), 2차 결과는 v2(2026-12)로 구분한다.

## 1차 기준 시점

| 소스 | 1차 기준 | 1차 결과 |
|---|---|---|
| PMC 메타데이터 | 10-21~10-26 sync | 9,447,831개, 37G |
| PMC 등급 판정 | 10-27 | 9,127,795편 중 A 등급 5,366,256편 |
| PMC 본문(A 등급, xml) | 10-29 | 5,350,364개, 591.9GB, 실패 15,692개 |
| PubMed 갱신본 | 10-19, pubmed26n1687까지 | 353개, 19.4GB |
| openFDA 의약품 라벨 | export_date 2026-10-16 | 14조각, 1.6GB |
| ClinicalTrials.gov | 10-19 | 607,349건, 2.0GB |
| OpenAlex 스냅샷 JSONL | 10-23 | 3,131개, 704G |

## 원칙

- 파일이 바뀌지 않는 소스(PubMed 갱신본, PMC 본문)는 1차와 같은 폴더에서 다시 실행한다. 스크립트가 이미 받은 파일을 건너뛰고 새 파일만 받는다.
- 통째로 다시 나오는 소스(openFDA, ClinicalTrials.gov)는 새 폴더 `/hdd_2/bio-data/v2-20261217`에 받는다. 같은 폴더에 받으면 1차 파일을 건너뛰거나 덮어쓴다.
- 내용이 고쳐지는 소스(PMC 메타데이터)는 받기 전에 바뀔 파일 목록을 먼저 파일로 남긴다.
- 같은 폴더를 두 사람이 동시에 받지 않는다.
- 실수로 덮어쓰는 것을 막으려면 sudo 권한자가 1차 폴더를 읽기 전용으로 바꾼다(선택).

```bash
sudo chmod -R a-w /hdd_2/bio-data/raw/openfda /hdd_2/bio-data/raw/ctgov /hdd_2/bio-data/raw/openalex
```

## 분담

| 나눈 기준 | 담당 4 | 담당 5 |
|---|---|---|
| 단계 수 | 5단계 | 5단계 |
| 소스 수 | 1곳(PMC) | 4곳(PubMed, openFDA, ClinicalTrials.gov, OpenAlex 확인) |
| 받는 양 | 4-2의 목록으로 확인한다. 1차 실패분 15,692개는 약 1.7GB로 추정한다(1차 평균 110.6KB × 15,692) | 약 6.8GB로 추정한다(3.2 + 1.6 + 2.0) |
| 기다리는 시간 | 길다(메타데이터 약 945만 개 비교, 등급 판정) | 짧다. 대신 확인할 항목이 많다 |
| 쓰는 폴더 | `/hdd_2/bio-data/raw/pmc`, `/hdd_2/bio-data/filtered` | `/hdd_2/bio-data/raw/pubmed`, `/hdd_2/bio-data/v2-20261217` |

## 공통 준비

```bash
id                                         # biodata 그룹이 보여야 한다(없으면 newgrp biodata)
df -h /hdd_2                               # 여유 공간이 100GB보다 적으면 시작하지 말고 팀에 알린다
cd /home/$USER/BioRag-VertorDB             # zip으로 받았다면 cd /hdd_2/bio-data/src/bio-rag-data
git pull                                   # GitHub에서 받은 경우에만
export BIO_DATA_ROOT=/hdd_2/bio-data
export BIO_OPERATOR=$USER
tmux new -s round2
```

## 담당 4 — PMC 증분 (아마존 S3)

모든 명령에 `--no-sign-request`를 붙인다. AWS 계정은 필요 없다.

**4-1. 1차 판정 결과를 v1으로 보관한다.** 4-4가 같은 파일을 새로 쓴다. `-n`은 이미 있는 파일을 덮어쓰지 않는다.

```bash
cp -n /hdd_2/bio-data/filtered/pmc_docs.csv /hdd_2/bio-data/filtered/pmc_docs_v1_20261027.csv
cp -n /hdd_2/bio-data/meta/pmc_license_distribution.json /hdd_2/bio-data/meta/pmc_license_distribution_v1_20261027.json
```

**4-2. 바뀔 메타데이터 목록을 남긴다.** `--dryrun`은 받지 않고 목록만 출력한다. `--delete`를 함께 쓰면 S3에서 사라진 파일도 목록에 나오지만 지우지는 않는다.

```bash
aws s3 sync --dryrun --delete --no-sign-request --region us-east-1 \
  s3://pmc-oa-opendata/metadata/ /hdd_2/bio-data/raw/pmc/metadata/ \
  > /hdd_2/bio-data/logs/pmc_meta_delta_20261217.txt
grep -c 'download:' /hdd_2/bio-data/logs/pmc_meta_delta_20261217.txt   # 새로 생기거나 바뀐 파일 수
grep -c 'delete:' /hdd_2/bio-data/logs/pmc_meta_delta_20261217.txt     # S3에서 사라진 파일 수
```

**4-3. 메타데이터를 갱신한다.** 사라진 파일은 지우지 않는다.

```bash
aws s3 sync --no-sign-request --region us-east-1 --only-show-errors \
  s3://pmc-oa-opendata/metadata/ /hdd_2/bio-data/raw/pmc/metadata/ \
  2>&1 | tee -a /hdd_2/bio-data/logs/pmc_metadata_sync_20261217.log
ls -f /hdd_2/bio-data/raw/pmc/metadata | wc -l
du -sh /hdd_2/bio-data/raw/pmc/metadata
```

**4-4. 등급을 다시 판정한다.** A 등급 편수를 v1의 5,366,256편과 비교해 기록한다.

```bash
python3 scripts/pmc.py grade
```

**4-5. 새 A 등급 본문을 받는다.** 1차와 같이 XML만 받는다. 새 논문과 1차 실패 15,692개만 받는다.

```bash
python3 scripts/pmc.py fetch --grade A --formats xml --workers 32
```

완료 기준: v1 파일과 변경 목록이 보관되어 있고, 새 A 등급 편수와 v1 대비 증감, 본문 실패 수를 RUNS.md에 기록했다.

## 담당 5 — PubMed, openFDA, ClinicalTrials.gov, OpenAlex 확인

**5-1. PubMed 기준본 연도를 확인한다.** NLM은 해마다 12월 무렵 다음 해 기준본(pubmed27n)을 낸다. 올해 일정은 확인하지 못했으므로 직접 본다. 기준본 폴더에 pubmed27n이 보이면 받지 말고 팀에 알린다(다시 받으면 약 70GB).

```bash
curl -s https://ftp.ncbi.nlm.nih.gov/pubmed/baseline/ | grep -o 'pubmed2[67]n[0-9]*\.xml\.gz' | sort -u | sed -n '1p;$p'
curl -s https://ftp.ncbi.nlm.nih.gov/pubmed/updatefiles/ | grep -o 'pubmed2[67]n[0-9]*\.xml\.gz' | sort -u | sed -n '1p;$p'
```

**5-2. PubMed 갱신본을 이어 받는다.** pubmed26n 갱신본이 있으면 가장 먼저 받는다. 새 기준본이 나오면 지난해 갱신본은 서버에서 내려갈 수 있다. 1688번부터만 받는다(약 59개, 약 3.2GB 추정).

```bash
python3 scripts/pubmed.py updates
```

**5-3. openFDA 새 판을 새 폴더에 받는다.** `list`의 export_date가 2026-10-16과 같으면 받지 않고 그 사실을 기록한다.

```bash
export BIO_DATA_ROOT=/hdd_2/bio-data/v2-20261217
python3 scripts/openfda.py list
python3 scripts/openfda.py download
```

**5-4. ClinicalTrials.gov 새 판을 새 폴더에 받는다.** 끝나면 저장 위치를 되돌린다.

```bash
echo $BIO_DATA_ROOT                        # /hdd_2/bio-data/v2-20261217 인지 확인
python3 scripts/ctgov.py size
python3 scripts/ctgov.py all
export BIO_DATA_ROOT=/hdd_2/bio-data
```

**5-5. OpenAlex 변경량을 확인한다(받지 않는다).** 스냅샷이 갱신되면 폴더가 통째로 바뀔 수 있어 증분이 수백 GB가 될 수 있다. 바뀔 파일 수만 기록하고 받을지는 팀이 정한다.

```bash
aws s3 sync --dryrun --delete --no-sign-request \
  s3://openalex/data/jsonl /hdd_2/bio-data/raw/openalex/data/jsonl \
  > /hdd_2/bio-data/logs/openalex_delta_20261217.txt
grep -c 'download:' /hdd_2/bio-data/logs/openalex_delta_20261217.txt
grep -c 'delete:' /hdd_2/bio-data/logs/openalex_delta_20261217.txt
```

완료 기준: PubMed MD5 실패가 0개다. openFDA와 ClinicalTrials.gov 새 판이 `/hdd_2/bio-data/v2-20261217`에 있다. `BIO_DATA_ROOT`를 `/hdd_2/bio-data`로 되돌렸다. OpenAlex의 바뀔 파일 수를 기록했다.

## 기록

끝낸 단계는 팀 페이지에서 체크하고, 스크립트가 출력한 기록 줄을 팀 페이지 '수집 기록'과 [RUNS.md](../RUNS.md)의 '2차 증분 다운로드 기록' 표에 남긴다.
