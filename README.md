# Deep Learning Projects

Three neural network projects in TensorFlow/Keras: one on text and two on images.

| Project | Notebook | Model | Result of the saved run |
|---|---|---|---|
| Movie review sentiment | `sentiment_analysis.ipynb` | Embedding + LSTM | 86.0% accuracy on 25,000 test reviews |
| Flower classification | `03.CNN_Flowers_with_GPU.ipynb` | CNN with data augmentation | 70.4% validation accuracy, 5 classes, 15 epochs |
| Happy or sad faces | `Image Classification/ImgClss.ipynb` | CNN | See the note below |

## The projects

**Sentiment analysis.** Trains on 25,000 IMDB reviews with a 5,000 word vocabulary, each padded or cut to 500 words, for 2 epochs. The dataset downloads by itself.

**Flowers.** 3,670 photos of daisies, dandelions, roses, sunflowers and tulips, split 80/20. Random flips, rotations and zooms are part of the model, and it uses a GPU when there is one. The dataset downloads by itself.

**Happy or sad.** A two-class classifier trained on 305 images. The images are not in this repo, so add your own in `Image Classification/data/happy` and `Image Classification/data/sad`. The notebook deletes files in those folders that are not valid images, so keep a copy.

## Run it

```bash
git clone https://github.com/Aaisha-Rani/Deep-learning-.git
cd Deep-learning-
pip install -r requirements.txt
jupyter notebook
```

## Good to know

- **Happy or sad:** the original run had an empty test set, and images could move between training and validation, so its validation accuracy (about 99%) is too optimistic. The split is fixed in the code, but the model has not been trained again on the original images yet.
- **Flowers:** training accuracy (80%) is higher than validation accuracy (70%), so the model overfits. Transfer learning would be the next step.
- Cells whose code was corrected have no saved output until you run them again.
