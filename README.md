# Kaggle-titanic
Project username: 
```
aigerim01EDU_astana_05_2026
```

Kaggle account used for submissions:
```
aigerimhappy
```

## Как запустить
```
python3 -m venv .venv
```
```
source .venv/bin/activate
```
```
pip install --upgrade pip
```
```
pip install -r requirements.txt
```
```
jupyter notebook
```

##
Among tested models, RandomForestClassifier achieved the best Kaggle public score.

Results:
- LogisticRegression: 0.77033 (submission.csv)
- LogisticRegression + additional engineered features: 0.76794 (submission_v3.csv)
- RandomForestClassifier: 0.77751 (submission_rf.csv)

Conclusion:
RandomForest generalized better on the Titanic dataset and handled feature interactions more effectively.
##

