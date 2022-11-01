Data distillation tries to create a much smaller synthetic dataset from a much larger one, without losing too much model accuracy. Similar to knowledge distillation but from point of view of data. Several resources below:

1) Authors use a distilled dataset that is 0.1% the size of the original one, while achieving almost just as good of a performance.
https://arxiv.org/pdf/2206.02626.pdf

2) Distilled dataset 0.1% size of original one achieves 90% accuracy of model trained on full dataset.
https://arxiv.org/pdf/2104.08448.pdf

Could be useful to manage computational resources more effectively given that we don't have cloud credits. 