# FAQ Retrieval using Query-Question Similarity and BERT-Based Query-Answer Relevance

## abstract
* 일반적인 접근 방식 : 학습에 대해서 레이블 데이터를 구축하여 사용함 --> 비용 소요
* 여기서는 비지도학습 방식을 제안함 
* BERT model을 relevance 계산에 사용
* QA 쌍의 수가  학습하기에는 양이 적음

## 요약

### FAQ 검색 
- 사용자질의(q)와 FAQ의 질문(Q)간의 유사도 계산이나, QA pair간의 유사도 계산을 통해 이루워짐
- FAQ 셋 사이즈들이  학습에 문제가 발생

### 제안 방법
- 비지도 학습모델에서 얻은 q-Q 유사도와 수집한 QA pairs들로부터 q-A 연관도를 조합하는 방법을 제안
- q-Q간의 어휘적 차이가 있다고 해도 BERT가 q-A 관련도를 입증하고. 두 모델을 조합하면서, 강건하고 높은 성능의 검색 시스템을 얻을수 있음

![model](https://cdn-ak.f.st-hatena.com/images/fotolife/H/Hironsan/20191004/20191004074354.png)

- q-Q similarity : TSUBAKI
	- TSUBAKI : 비지도 검색 엔진, OKAPI BM25 기반
	- 문장의 의존 구조, 단어를 검색에 사용
	- 플렉서블 매칭을 위하여, 동의어 검색도 가능(사전/웹코퍼스 기반)
	- Similarity(q, Q) 계산
- q-A relevance : BERT
	- BERT를 이용하여 q-A relevance를 계산
	- (Q,A) : positive example
	- (Q, !A) : negative example
	- two-class classification problem
	- Relevance(Q,A) == 1, Relevance(Q,!A) == 0
	- search : Relevance(q, Ai) (i=1,...M)
- TSUBAKI와 BERT 조합
	- 1. BERT의 출력 결과 상위 10개를 취함
	- 2. TSUBAKI 점수가 alpha(임계치?) 보다 큰것들에 대해서 TSUBAKI 점수로 정렬
	- 3. 나머지들에 대해서는 Similarity( q,Q)*t + Relevance(q,A) ( t는 hyper-parameter) 로 정렬 
	- 4. 질의가 길어지면 TSUBAKI 점수가 높아지게 됨, 그래서 아래 수로 그 점수를 나눠줌
	-    Count(ContentWords)\*k1 + Count(DependencyRelations)\*k2

![evaluation](https://cdn-ak.f.st-hatena.com/images/fotolife/H/Hironsan/20191004/20191004080908.png)

## Link
- https://hironsan.hatenablog.com/entry/faq-retrieval-using-query-question-similarity-and-bert-based-query-answer-relevance
- https://arxiv.org/abs/1905.02851
