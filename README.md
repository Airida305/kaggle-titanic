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
Первый baseline: LogisticRegression + базовые features: Sex, Pclass, Age, Fare, Embarked, Title, FamilySize, IsAlone; preprocessing через Pipeline, OneHotEncoding для категорий

Вывод: Рабочий baseline, но score ниже минимального требования


- LogisticRegression + additional engineered features: 0.76794 (submission_v3.csv)
Добавлены дополнительные features: AgeBin, FareBin, HasCabin

Вывод: Score упал, значит признаки добавили шум или не помогли модели


- RandomForestClassifier: 0.77751 (submission_rf.csv)
Перешли с LogisticRegression на RandomForestClassifier; модель лучше ловит nonlinear relationships и interactions между признаками

Вывод: Лучший результат на данный момент

- RandomForest + GridSearchCV: 0.77033 (submission_rf_2.csv)
RandomForest после tuning/GridSearchCV: max_depth=7, min_samples_leaf=2, min_samples_split=5, n_estimators=200

Вывод: CV улучшился, но Kaggle score упал; значит tuning переоптимизировался под train/CV и хуже обобщился на Kaggle public test


Conclusion:
 Было протестировано несколько итераций моделей и отправлено несколько submission на Kaggle.

Первый submission использовал LogisticRegression как baseline-модель с базовым feature engineering. Были использованы признаки: Sex, Pclass, Age, Fare, Embarked, Title, FamilySize и IsAlone. Результат на Kaggle Public Leaderboard составил 0.77033.

Во второй итерации были добавлены дополнительные признаки: AgeBin, FareBin и HasCabin. Однако результат ухудшился до 0.76794, поэтому было сделано предположение, что данные признаки добавляют шум и не улучшают качество модели.

В третьей итерации модель была заменена на RandomForestClassifier. Эта модель лучше работает с нелинейными зависимостями и взаимодействиями между признаками. Результат улучшился до 0.77751, что стало лучшим Kaggle score на данном этапе.

После этого был выполнен GridSearchCV для подбора гиперпараметров RandomForestClassifier. Локальный cross-validation score улучшился, однако Kaggle Public Score снизился до 0.77033. Это показало, что модель переобучилась на train/cross-validation данных и стала хуже обобщаться на hidden Kaggle test set.

RandomForest generalized better on the Titanic dataset and handled feature interactions more effectively.


##

