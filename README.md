# U-Net vs YOLO-seg

Учебный проект по семантической сегментации животных на датасете Oxford-IIIT Pet.

Весь код и полный процесс находятся в одном файле:

- `notebooks/pet_segmentation_comparison.ipynb`

Notebook сравнивает четыре модели:

- классическую U-Net, обученную с нуля;
- ConvNeXt-Tiny U-Net 2025 с ImageNet-весами;
- предобученную YOLO11n-seg после fine-tuning;
- предобученную YOLO26n-seg после fine-tuning.

Модели оцениваются по Dice и IoU. В notebook также выводятся исходные изображения, ground truth и предсказанные маски.

## Google Colab

1. Загрузите этот репозиторий на GitHub.
2. Откройте `notebooks/pet_segmentation_comparison.ipynb` через Google Colab.
3. Выберите `Runtime -> Change runtime type -> T4 GPU`.
4. Для smoke-test установите `QUICK_MODE = True`, для итогового эксперимента оставьте `False`.
5. Выполняйте ячейки сверху вниз.

Все библиотеки устанавливаются в первой ячейке. Датасет, предобученные веса и результаты скачиваются или создаются внутри Colab и не хранятся в репозитории. Ноутбук также работает в локальном Jupyter: в этом случае папки `data`, `results` и `yolo_pets` создаются в текущей директории.

В полном режиме используются все train/validation/test-примеры, 20 эпох, размер `320×320`, batch 8, mixed precision и cosine learning-rate schedule. Ноутбук строит графики обучения U-Net, YOLO-seg и итоговый bar chart Dice/IoU.

## Источники

- Oxford-IIIT Pet: https://www.robots.ox.ac.uk/~vgg/data/pets/
- Torchvision dataset: https://docs.pytorch.org/vision/stable/generated/torchvision.datasets.OxfordIIITPet.html
- Ultralytics segmentation: https://docs.ultralytics.com/tasks/segment/

## Ошибка `metadata.widgets`

Если Colab сохранил выполненную копию с ошибкой `the 'state' key is missing from
'metadata.widgets'`, исправьте её без удаления графиков:

```bash
python3 repair_notebook_metadata.py path/to/executed_notebook.ipynb
```

Скрипт удаляет только widget-metadata и widget-view MIME. Текстовые outputs и
Matplotlib PNG-графики остаются в notebook.
