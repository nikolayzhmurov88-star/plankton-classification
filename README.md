# Plankton Classification

Сессионный проект: классификация изображений планктона при ограниченном количестве обучающих данных.

## Цель проекта

Исследование эффективности собственной свёрточной нейронной сети (CNN) и различных стратегий fine-tuning предобученной ResNet18 при ограниченном количестве обучающих изображений.

## Датасет

[WHOI-Plankton](https://github.com/hsosik/WHOI-Plankton)

Индивидуальный вариант: **U–Z (201–500 изображений на класс)**.

- Количество классов: 7.
- Количество изображений: 2406.
- Train: 1684 изображения (70%).
- Validation: 361 изображение (15%).
- Test: 361 изображение (15%).
- Random Seed: 42.

Подготовленный датасет автоматически загружается из Google Drive при запуске ноутбука.

## Используемые технологии

- Python 3.12
- PyTorch и Torchvision
- CUDA 12.8
- Jupyter Notebook
- NumPy и Pandas
- Pillow
- Scikit-learn
- Matplotlib и Seaborn
- gdown

## Установка и запуск

### Клонирование репозитория

```bash
git clone https://github.com/nikolayzhmurov88-star/plankton-classification.git
cd plankton-classification
```

### Создание виртуального окружения

**Windows (PowerShell):**

```powershell
py -3.12 -m venv plankton_env
.\plankton_env\Scripts\Activate.ps1
```

**Ubuntu 24.04 (Bash):**

```bash
sudo apt update
sudo apt install -y python3.12 python3.12-venv
python3.12 -m venv plankton_env
source plankton_env/bin/activate
```

### Установка зависимостей

Для Windows и Ubuntu:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Для обучения на GPU необходим совместимый драйвер NVIDIA. Отдельная установка CUDA Toolkit не требуется.

### Регистрация Jupyter Kernel

```bash
python -m ipykernel install --user --name plankton_env --display-name "Python (plankton_env)"
```

### Запуск проекта

Открыть `plankton_classification.ipynb` в VS Code с установленными расширениями Python и Jupyter, выбрать ядро `Python (plankton_env)` и последовательно выполнить все ячейки.

## Структура проекта

```text
plankton-classification/
├── plankton_classification.ipynb
├── plankton_report.pdf
├── requirements.txt
├── README.md
└── .gitignore
```

Весь исследовательский процесс реализован в одном ноутбуке.

Загрузка датасета и создание директорий для хранения данных (`data/`), весов моделей (`models/`) и результатов экспериментов (`runs/`) выполняются автоматически.

## Эксперименты

- Разведочный анализ данных (EDA).
- Предобработка и аугментация изображений.
- Обучение собственной CNN без аугментаций и с аугментациями.
- Исследование влияния гиперпараметров CNN.
- Обучение ResNet18 в четырёх режимах fine-tuning.
- Сравнение моделей на одинаковых train/validation/test выборках.
- Анализ метрик, ошибок классификации и переобучения.

Основная метрика сравнения моделей — **Macro F1-score**.

Максимальное количество эпох - 50. Для итогового тестирования используются веса моделей, соответствующие максимальному значению Validation Macro F1.

## Результаты исследования

Проведено девять основных экспериментов.

| Конфигурация | Val Macro F1 | Test Accuracy | Test Macro F1 |
|---|---:|---:|---:|
| CNN без аугментаций | 0.7082 | 0.7147 | 0.6696 |
| CNN с аугментациями | 0.7342 | 0.7562 | 0.7065 |
| CNN GELU | 0.7717 | 0.7507 | 0.7239 |
| CNN Batch Size = 64 | 0.7028 | 0.6981 | 0.6567 |
| CNN Dropout = 0.1 | 0.7427 | 0.7784 | 0.7361 |
| ResNet18 fc | 0.8798 | 0.8476 | 0.8296 |
| ResNet18 layer4 + fc | **0.9600** | 0.9252 | 0.9099 |
| ResNet18 layer3 + layer4 + fc | 0.9505 | **0.9363** | **0.9269** |
| ResNet18 Full Fine-tuning | 0.9450 | 0.9197 | 0.9016 |

## Основные выводы

- Применение аугментаций повысило Test Macro F1 базовой CNN на 3.69 п.п.
- Все четыре конфигурации предобученной ResNet18 превзошли собственную CNN по Test Macro F1.
- Лучшей конфигурацией по валидационной выборке является ResNet18 с обучаемыми слоями `layer4 + fc`.
- Максимальный результат на тестовой выборке показала ResNet18 с обучаемыми слоями `layer3 + layer4 + fc`: Accuracy = 0.9363, Macro F1 = 0.9269.
- Полное размораживание ResNet18 не обеспечило дополнительного прироста качества.
- Наиболее сложным для классификации во всех экспериментах оказался класс `other_interaction`.

В исследованных условиях Transfer Learning и частичный Fine-tuning обеспечили существенное преимущество перед обучением собственной CNN с нуля.

## Отчёт

[Итоговый отчёт по исследованию (PDF)](plankton_report.pdf)

Отчёт содержит описание датасета, архитектур моделей, параметров обучения, графики процесса обучения, сравнительные таблицы метрик, F1-score по классам, матрицы ошибок и исследовательские выводы.