# Dataset: Flickr8k (Task C3)

- **Source**: Kaggle (`adityajn105/flickr8k`) / University of Illinois Flickr8k archive
- **URL**: https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Size**: 8,091 images x 5 captions each (40,455 captions)

## How to Download

Using Kaggle CLI (requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```

Expected structure: `data/Images/*.jpg` and `data/captions.txt` (or `Flickr8k.token.txt`).
