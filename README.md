# 🚀 PySpark Data Analysis & Engineering Practice

연세대학교 디지털애널리틱스융합협동과정 **"빅데이터 실무 활용"** 과목 수강 및 실습 코드를 기록한 레포지토리입니다. 
대용량 데이터 처리를 위한 분산 처리 프레임워크인 **Apache Spark(PySpark)**를 활용하여, RDD 기반의 기초적인 데이터 변환부터 Spark SQL을 이용한 분석, 그리고 ETL 파이프라인 구축 실습을 진행했습니다.

<br>

## 🛠️ Tech Stack
- **Language:** Python
- **Big Data Framework:** Apache Spark (PySpark)
- **Data Analysis:** Pandas, NumPy
- **Environment:** Jupyter Notebook

<br>

## 💡 Key Highlights (핵심 학습 내용)

포트폴리오의 핵심이 되는 주요 과제와 실습 내용입니다. 단순히 코드를 작성하는 것을 넘어, **분산 처리 환경에서의 성능 최적화**를 고민했습니다.

* **Titanic Data Analysis with Spark Core (RDD)** `[Assignment_02]`
  * 타이타닉 생존자 데이터를 Spark SQL이 아닌 순수 **Spark Core(RDD)** 기능만으로 전처리하고 분석했습니다.
  * 🚀 **성능 최적화 고민:** `과제2-좋음`과 `과제2-나쁨` 코드를 비교하며, 분산 환경에서 데이터 셔플링(Shuffling) 비용이 큰 `groupByKey` 대신, 로컬 연산을 먼저 수행하는 `reduceByKey`를 활용하여 네트워크 트래픽과 메모리 부하를 줄이는 코드 최적화를 직접 실습했습니다.

* **Log Data ETL Pipeline** `[Assignment_03]`
  * 대용량 검색어 로그 데이터(`sample_impression.log`)를 다루며 데이터 추출(Extract), 변환(Transform), 적재(Load)의 전 과정을 실습했습니다.

<br>

## 📂 Repository Structure (폴더 구조)

이 레포지토리는 크게 3가지 영역(정규 강의 실습, 과제, 데이터)으로 나뉘어 있습니다.

```text
📦 BigData_Practical_UseCases
├── 📄 README.md                 # 과목 소개 및 핵심 학습 내용
│
├── 📂 Data                      # 실습 및 과제용 데이터셋 (일부 대용량 파일 제외)
│   ├── titanic.csv
│   ├── wiki_wordcount.txt
│   └── sample_impression.log
│
├── 📂 Lectures                  # 정규 강의 주차별 실습 자료
│   ├── Lecture_06_Basic_Numpy_Operation.ipynb
│   ├── Lecture_07_Basic_Pandas.ipynb
│   ├── Lecture_08_Basic_Spark.ipynb
│   ├── Lecture_09_Spark_Cluster_Word_Count.ipynb
│   ├── Lecture_10_Spark_SQL_DataFrames.ipynb
│   ├── Lecture_13_Popular_Search.ipynb
│   └── Lecture_14_Autocomplete.ipynb
│
└── 📂 Assignments               # 직접 작성한 과제 제출물 및 최적화 예제
    ├── 📁 Assignment_01
    │   └── Assignment_1_PySpark_Init.ipynb
    ├── 📁 Assignment_02_Titanic_RDD
    │   ├── Assignment_2_Titanic.ipynb
    │   └── 📁 Code_Quality_Examples
    │       ├── Good_Code_Example.ipynb   # reduceByKey 활용 사례
    │       └── Bad_Code_Example.ipynb    # groupByKey 등 비효율적 사례
    └── 📁 Assignment_03_ETL_Pipeline
        └── Assignment_3_ETL_Pipeline.ipynb
⚙️ How to Run (실행 방법)
로컬 환경에서 코드를 실행하려면 findspark 및 pyspark 패키지 설치가 필요합니다.

Bash
# PySpark 및 의존성 패키지 설치
pip install pyspark findspark pandas numpy
각 Jupyter Notebook의 첫 번째 셀에는 PySpark 환경을 초기화하는 코드가 포함되어 있습니다.

Python
import findspark
findspark.init()
import pyspark
sc = pyspark.SparkContext(appName="myAppName")
⚠️ Note
Data/ 폴더 내 일부 파일(.log, .csv)의 크기가 큰 경우, GitHub의 파일 용량 제한(100MB)으로 인해 .gitignore에 등록되거나 일부 샘플 데이터만 업로드되어 있을 수 있습니다.