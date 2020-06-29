### 라이브러리
- CRAN [https://www.rdocumentation.org](https://www.rdocumentation.org)
- [실무공개된 책](https://thebook.io/006723/ch02/03/06-1/)

### 데이터타입
- [팩터와 level 잘 설명한 블로그](https://jeongchul.tistory.com/491)
### ggplot
- [ggplot 잘 설명한 블로그](https://tariat.tistory.com/669)
- [ggplot에서 melt함수 잘 설명한 블로그](https://kkokkilkon.tistory.com/17)

### google vis
- [google vis 잘보여주는 예제](https://cran.r-project.org/web/packages/googleVis/vignettes/googleVis_examples.html)
- [한국지도를 활용한 사례를 보여주는 블로그](https://m.blog.naver.com/PostView.nhn?blogId=goldenezkang&logNo=220059447989&proxyReferer=https:%2F%2Fwww.google.com%2F)

### 워드 클라우드
- [KoNLP로 워드 클라우드 만들기 블로그: 콩삼님](https://blog.naver.com/kongsam/221592507294)
- [워드클라우드 생성기](http://wordcloud.kr)
- [네이버검색 크롤링 설명 블로그: 베어베어스님](http://blog.naver.com/PostView.nhn?blogId=nife0719&logNo=221342314551&parentCategoryNo=&categoryNo=30&viewDate=&isShowPopularPosts=false&from=postView)
- [보통명사 추출하는 설명 블로그: 가벼운블로그님](https://lightblog.tistory.com/56?category=733817)

### Code
- CSV파일 불러오기 <br>
`
  data1 <- read.table("D:\\DATA\\\example.csv", header=T, sep=",")
`
- txt파일 불러오기<br>
`
data2<- read.table("D:\\DATA\\\example.txt")
`
- 탭구부된 txt파일 불러오기<br>
`
data2 <- read.table("D:\\DATA\\\example.txt", sep="\t")
`
- 엑셀(xls/xlsx)파일 불러오기<br>
`
data2<- read.table("D:\\DATA\\\example.txt")
`
- 엑셀이 없으면<br>
`
library(RDBC)
new <- odbcConnectExcel("c:\\data\\mydata") # 확장자가 생략되어 있음을 주의
yourdata <- sqlFetch(new, "Sheet1") # 시트명은 대소문자 구분
close(new)
`




### PCA(Principal Component Analysis)
- [R princomp 함수실행을 설명한 블로그](https://kmrho1103.tistory.com/tag/princomp)
- [PCA의 원리를 설명한 블로그](https://m.blog.naver.com/PostView.nhn?blogId=sw4r&logNo=221031465518&proxyReferer=https:%2F%2Fwww.google.com%2F)
- [eigenvector와 연계하여 설명한 블로그](https://blog.naver.com/je1206/220818602286)
- [공분산행렬, 상관계수 행렬 설명한 홈페이지](https://datascienceschool.net/view-notebook/4cab41c0d9cd4eafaff8a45f590592c5/)
  : PCA에서는 상관계수 행렬을 주로 사용) 

## 시계열 모형
- 정상성(Stationary): 평균이 일정, 분선이 시점의 의존하지 않음, 공분산은 단지 시차에만 의존, 시점자체 의존하지 않음
- 비정상 시계열: 정상 시계열로 변환하여 분석 수행
  - 자료의 이상점(Outlier) 제거, 개입(Intervention)은 회귀분석
  - 추세가 보이는 자료(평균이 일정하지 않음): 차분(Difference)를 이용하여 정상 시계열로 변환
  - 시간에 따라 분산이 일정하지 않은 경우: 변환(Transformation)을 통해 정상 시계열 변환
- AR(AutoRegressive model) 자기 회귀 모형
  - 현 시점의 자료가 p시점 전의 유한개의 과거 자료로 설명될 수 있다는 의미 AR(p)모형
  - ACP(Auto-Correlation Function), PACT(Partial ACP) 로 식별
- MA(Moving Average model) 이동 평균 모형
  - 현 시점의 자료를 유한개의 백색잡음의 선형결합으로 표현되었기 때문에 항상 정상성을 만족: 정상성 가정 불필요
  - 백색잡음(White noise process): 대표적 정상 시계열, 시계열 분석에서는 오차항을 의미
  - 백색잡음 a_t는 독립이고, 같은 분포를 따르며 평균이 0이고 분산이 sigma^2_a인 확률변수 a_t = iid(0, sigma^2_a)
- ARIMA(AR Integrated MA) 자기회귀 누적이동평균모형
  - 대부분의 많은 시계열 자료가 ARIMA 따름, 기본적으로 비정상 시계열 모형이므로 차분이나 변환을 통해 AR이나 MA, ARMA로 정상화
  - ARIMA(p, d, q): p는 AR모수, q는 MA모수, d: ARIMA에서 ARMA로 정상화할때 몇번이나 차분을 했는지 의미
    d=0이면 ARMA(p, q) 
 - 분해 시계열: 시계열에 연향을 주는 일반적인 요인을 시계열에서 분리해 분석하는 방법
   - 추세요인(Trend factor), 계절요인(seasonal), 순환요인(Cyclical), 불규칙요인(Irregular)

## Clustering
 - **k-means**: 원하는 군집 수(k) 지정, 초기값에 따라 군집 결과가 크게 달라질 수 있다, 군집의 매 단계마다 군집 중심으로부터 오차제곱합을 최소화하는 방향으로 군집을 형성해나가는 탐욕적(greedy)알고리즘으로 간주, 안정된 군집은 보장하지만 전체적으로 최적이라는 것은 보장하지 못한다.

## 사회연결망 분석(SNA)
 - **중심성(Centrality)**
   - 연결정도 중심성(Degree): 한 노드에 직접적으로 연결된 노드의 합, 연결된 노드의 수가 많을 수록 중심성이 높아진다
   - 근접 중심성(Closeness): 각 노드간의 거리를 근거로 중심성을 측정, 한 노드로부터 다른 노드에 도달하기까지 필요한 최소단계의 합으로 정의, 근접중심성이 높을 수록 네트워크의 중앙에 위치하게 된다.
   - 매개 중심성(Betweeness): 한 노드가 연결망 내의 다른 노드들 사이의 최다 경로 위에 위치하면 할수록 그 노드의 매개 중심성이 높다, 각 네트워크 깐비교를 위해 상대적 매개 중심성이 사용된다.
   - 위세 중심성(eignevector): 연결된 노드의 중요성에 가중치를 둬 노드의 중심성을 측정, 보나시치(Bonacich)권력지수, 영향력이 높은 노드와의 연결이 자신의 영향력(위세)를 키울수 있다.

## ROC(Receiver Operating Characteristic)
- 두 분류 분석 모형을 비교 분석 결과를 가시화할 수 있다는 점에서 유용한 평가도구
- x축: FP Ratio(1-특이도), y축: 민감도
- 평가기준: ROC그래프의 아래 면적(Area Under the ROC Cureve, AUC)이 넓을 수록 좋은 모형
   TPR  |<br>
        |<br>
        |_________ FRR
- [Confusion matrix 조대협님의 블로그](https://bcho.tistory.com/tag/혼동%20행렬)

## 의사결정나무 분석
- [잘 설명한 블로그: 아이리스님](https://m.blog.naver.com/PostView.nhn?blogId=pmw9440&logNo=221591538223&proxyReferer=https:%2F%2Fwww.google.com%2F)
- [충북대학교 자료](http://contents2.kocw.or.kr/KOCW/document/2017/chungbuk/najonghwa/6.pdf)