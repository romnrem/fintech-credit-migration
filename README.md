# Моделирование миграций кредитного портфеля

В первой ячейке ноутбука приведено условие варианта 5. Далее идут решение методом наименьших квадратов и сравнение оценок с параметрами симуляции. [Ноутбук задания](notebooks/assignment-5.ipynb)

Ноутбук генерирует данные сам, используя симулятор и базовую конфигурацию. [Код симулятора](src/fintech_mmkp/simulation.py), [Конфигурация](configs/config.yaml)

## Запуск

Установите `uv` и выполните команды из корня репозитория. [Установка `uv`](https://docs.astral.sh/uv/getting-started/installation/)

```bash
uv sync --locked
uv run --locked --with jupyterlab jupyter lab notebooks/assignment-5.ipynb
```

В открывшемся JupyterLab выберите ядро **Python 3** и выполните **Run → Run All Cells**.
