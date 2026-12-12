# Klasifikace odpadu pomocí datasetu TrashNet

## Přehled projektu

Tento projekt se zaměřuje na klasifikaci obrázků odpadu do šesti kategorií pomocí metod hlubokého učení (Deep Learning) a konvolučních neuronových sítí (CNN).

Cílem projektu je porovnat vlastní konvoluční neuronovou síť natrénovanou od začátku s předtrénovaným modelem ResNet18 využívajícím transfer learning.

## Dataset

Projekt využívá dataset TrashNet.

Dataset obsahuje šest kategorií:

- Karton (Cardboard)
- Sklo (Glass)
- Kov (Metal)
- Papír (Paper)
- Plast (Plastic)
- Směsný odpad (Trash)

Celkový počet obrázků: **2 527**

Rozdělení datasetu:

- Trénovací množina: 1 768 obrázků (70 %)
- Validační množina: 379 obrázků (15 %)
- Testovací množina: 380 obrázků (15 %)

## Použité modely

### Model A – Vlastní CNN

Konvoluční neuronová síť navržená a natrénovaná od začátku.

- Tři konvoluční vrstvy
- Max pooling
- Plně propojené vrstvy
- Šest výstupních tříd

Přesnost na testovací množině: **67,63 %**

### Model B – ResNet18

Předtrénovaný model ResNet18 využívající váhy získané trénováním na datasetu ImageNet a metodu transfer learning.

Nejprve byl model trénován se zmrazenými parametry extrakční části. Následně byl proveden fine-tuning, při kterém byla uvolněna poslední konvoluční část sítě (layer4).

Počáteční přesnost na testovací množině (zmrazený model): **83,95 %**

## Experimenty

1. **Optimalizace hyperparametrů:** Porovnání různých hodnot learning rate a velikostí batch size.
2. **Rozšíření dat (Data Augmentation):** Porovnání trénování bez rozšíření dat a s použitím rozšíření dat.
3. **Fine-tuning:** Porovnání zmrazeného modelu ResNet18 s modelem, u kterého byla uvolněna poslední konvoluční vrstva.

### Výsledky

| Experiment | Přesnost na validační množině |
|---|---:|
| ResNet18 se zmrazenými parametry | 84,96 % ± 0,70 % |
| ResNet18 po fine-tuningu | 92,08 % ± 0,53 % |

Uvedené výsledky představují průměrnou přesnost a směrodatnou odchylku ze tří opakování s různými náhodnými seedy (42, 123 a 2026).

Fine-tuning zvýšil průměrnou přesnost o **7,12 procentního bodu**.

## Použité technologie

- Python
- PyTorch
- Torchvision
- Google Colab
- NumPy
- Matplotlib
- Scikit-learn

## Spuštění projektu

1. Otevřete soubor `Semestralni_prace.ipynb` v prostředí Google Colab.
2. Spusťte jednotlivé buňky notebooku postupně.
3. Dataset se stáhne automaticky.

## Použitý hardware

Experimenty byly provedeny v prostředí Google Colab s využitím grafické karty NVIDIA Tesla T4.

## Autor

Khantushig Bayarsaikhan
