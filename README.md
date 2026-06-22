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

```
python scripts/titanic_model.py
```

## Описание проекта

Цель проекта — построить модель машинного обучения для предсказания выживания пассажиров Титаника на основе информации о пассажирах.

Проект выполнен в рамках соревнования Kaggle Titanic: Machine Learning from Disaster.
Best model: Logistic Regression / Random Forest
Cross-validation score: например 0.80
Kaggle public score: например 0.78...
Expected score: close to 78.9%

## Структура проекта

```
project
│   README.md
│   requirements.txt
│   username.txt
│
└───data
│   └──   train.csv
│   └──   test.csv
|   └──   gender_submission.csv
│
└───notebook
│   └──   EDA.ipynb
|
|───scripts
│.  └── titanic_model.py
└── submission_rfgs_final2.csv


```

## Исследовательский анализ данных (EDA)

В ходе анализа были исследованы:

распределение пассажиров по полу;
распределение пассажиров по классам;
влияние возраста на выживаемость;
влияние порта посадки;
влияние размера семьи;
влияние наличия каюты;
влияние стоимости билета.


## Feature Engineering

Были созданы следующие признаки:

Признак	Описание
Title	Титул пассажира, извлеченный из имени
FamilySize	Размер семьи (SibSp + Parch + 1)
IsAlone	Пассажир путешествует один или нет
Has_Cabin	Наличие информации о каюте
Deck	Палуба, извлеченная из номера каюты
TicketFreq	Количество пассажиров с одинаковым билетом
AgeBin	Возрастная группа
FareBin	Категория стоимости билета


## Обработка пропусков
Age — заполнен медианой внутри групп титулов.
Embarked — заполнен наиболее частым значением.
Fare — заполнен медианой для соответствующего класса пассажира.
Cabin — использован для создания признаков Has_Cabin и Deck.


## Лучшая модель

Лучший результат на Kaggle показала модель Random Forest с подбором гиперпараметров через GridSearchCV.

Cross Validation Score:
0.8417

Kaggle Public Score:
0.79425

Expected score: 
78.9%+

## Результат Kaggle

Публичный результат Kaggle:

0.79425 
_____

Результат соответствует ожидаемому уровню качества для данного набора данных.

## Автор

Aigerim Akhmetova
______

