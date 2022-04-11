기본: 웹엑스 접속, 시험용 카메라 셋팅, 줌 통한 화면 녹화,

pandas, matplotlib, numpy, sklearn 의 API reference 부분 켜두기


**1. Overview 확인**
* 문제에서 요구하는 방법론 확인
* random seed 고정
* 베이스라인 확인

**2. Data 확인**
* 데이터 셋 확인
* 문제 제출 형식 확인(예, 'train.csv 로 학습 후, test.csv 데이터에 대한 예측을 sample.csv 형식으로 업로드해 주시길 바랍니다.'

**3. 기계학습 문제 풀기**
* Kaggle의 'Code' 부분 들어가서 'New Notebook' 누르기

**4. 기계학습의 일반적인 실습 순서**
1. 데이터셋 불러오기

* seaborn 라이브러리 사용, 유명한 데이터 셋 대부분 지원(예: Iris)

2. 데이터셋 카테고리의 실수화

* setosa, versicolor, virginica -> "0", "1", "2"

3. 데이터 분할

* 학습데이터와 테스트 데이터로 나누기

4. (옵션) 입력데이터의 표준화

5. 모형 추정 혹은 사례중심학습

<중간고사 범위: KNN(KNeighborsClassifier & KNeighborsRegressor: 레이블로 분류하는 것이 아니라 실제 점수를 예측), 

Logistic Regression, 

판별 분석LDA&mna로 다른 것들이 쓰임 QDA
Discriminant Analysis
6. 결과 분석

* confusion matrix로 확인


