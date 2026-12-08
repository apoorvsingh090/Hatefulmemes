# Hatefulmemes — Facebook Hateful Memes challenge notebook (2022)

Exploratory notebook for the [Hateful Memes](https://drivendata.org/competitions/65/facebook-hateful-memes-challenge/)
multimodal classification challenge: load `train.jsonl`/`dev.jsonl` + meme
images, split samples by label, and inspect hateful vs non-hateful examples
(TensorFlow/PIL/matplotlib).

## Run

Open in Colab (badge in the notebook) or locally: download the dataset
zip (scripted presigned S3 URL in cell 1 — may have expired; get a fresh
link from DrivenData), unzip with password `KexZs4tn8hujn1nK`, then run
top to bottom. Repos/data are not redistributed here.

## Caveats

Kept as an early multimodal-ML artifact: no final model/score is claimed,
plots are commented out in places, and TF/Colab APIs have drifted since
2022. Content warning: the dataset contains hateful memes by design (it is
a moderation-research corpus).

MIT licensed (code/notebook in this repo; dataset under DrivenData terms).
