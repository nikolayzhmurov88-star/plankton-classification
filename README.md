# Plankton Classification

Сессионный проект: классификация изображений планктона при ограниченном количестве обучающих данных.

## Цель проекта

Исследование эффективности собственной свёрточной нейронной сети (CNN) и различных стратегий fine-tuning предобученной ResNet18 при ограниченном количестве обучающих изображений.

## Датасет

[WHOI-Plankton](https://huggingface.co/datasets/project-oceania/whoi-plankton)

Индивидуальный вариант: **U–Z (201–500 изображений на класс)**.

## Используемые технологии

- Python 3.12
- PyTorch и Torchvision
- CUDA 12.8
- Jupyter Notebook
- Scikit-learn
- Hugging Face Datasets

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
├── requirements.txt
├── README.md
└── .gitignore
```

Весь исследовательский процесс реализован в одном ноутбуке. Загрузка датасета и создание директорий для хранения данных, весов моделей и результатов экспериментов выполняются автоматически.

## Эксперименты

- Обучение собственной CNN с аугментациями и без них.
- Исследование гиперпараметров CNN.
- Обучение ResNet18 в четырёх режимах fine-tuning.
- Сравнение моделей в одинаковых условиях.
- Анализ метрик, ошибок классификации и переобучения.

Основная метрика сравнения моделей — **Macro F1-score**.
