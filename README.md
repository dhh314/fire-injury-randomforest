# 랜덤포레스트를 이용한 화재 인명피해 발생 여부 예측
- 데이터: 소방청_연간화재통계_2024 (공공데이터포털)
 https://www.data.go.kr/data/15060386/fileData.do
- 모델: RandomForestClassifier (트리 100개, class_weight='balanced', min_samples_leaf=10)
- 결과: 정확도 0.85, 재현율 0.49, F1 0.23