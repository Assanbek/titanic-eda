# 🚢 Titanic — Survival Prediction

Мой первый проект по Data Science: предсказание выживания пассажиров Титаника.

## Описание

Классическая задача бинарной классификации на основе датасета [Titanic — Machine Learning from Disaster](https://www.kaggle.com/c/titanic) с Kaggle.

Цель — по характеристикам пассажира (пол, возраст, класс каюты и т.д.) предсказать, выжил он или нет.

## Результаты

| Модель              | Accuracy |
|---------------------|----------|
| Random Forest       | 0.8268   |
| Logistic Regression | 0.8100   |

## Стек

- Python 3
- pandas, numpy
- scikit-learn
- matplotlib / seaborn
- Jupyter Notebook

## Структура проекта

```
├── titanic.ipynb      # Основной ноутбук с анализом и моделями
├── requirements.txt   # Зависимости
└── README.md
```

## Как запустить

```bash
# Клонировать репозиторий
git clone https://github.com/Assanbek/titanic-eda.git
cd titanic

# Установить зависимости
pip install -r requirements.txt

# Открыть ноутбук
jupyter notebook titanic.ipynb
```

## Что было сделано

1. Exploratory Data Analysis (EDA)
2. Обработка пропусков и feature engineering
3. Обучение и сравнение моделей (Random Forest, Logistic Regression)
4. Оценка качества на тестовой выборке
