# Titanic

## Описание проекта

Предсказание выживания пассажиров Титаника на основе их характеристик (пол, возраст, класс билета и т.д.)

## Файлы в проекте
`Titanic.csv` - Исходные данные (891 пассажир, 12 признаков)
Untitled.ipynb - Jupyter ноутбук с полным кодом (EDA + Feature Engineering + модели)
correlation_with_target.csv - Корреляция признаков с выживанием
missing_values.csv - Статистика пропусков в данных
venv/ - Виртуальное окружение Python


###Краткие результаты
**EDA**
- Выжило 38.4% пассажиров

- Женщины выживают в 4 раза чаще мужчин

- Пассажиры 1 класса выживают в 2.5 раза чаще 3 класса

**Feature Engineering**
Созданы новые признаки: Title, FamilySize, IsAlone, HasCabin, AgeGroup, FarePerPerson, Pclass_Age

Модели (5-fold CV)
1. Logistic Regression
2. Random Forest
3. Gradient Boosting
4. Neural Network

Лучшая модель
Gradient Boosting — accuracy 83.95% на кросс-валидации

Выводы
- Главные факторы выживания: пол, класс билета, возраст, социальный статус

- Созданные признаки (особенно Title) значительно улучшили качество

- Gradient Boosting показал лучший результат среди всех моделей