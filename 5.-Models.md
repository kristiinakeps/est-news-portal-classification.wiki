# Models

Two types of models were used for classification: CNN and EstBERT. Both gave promising results, however CNN was mostly used due to training time and memory constraints. Different inputs like the title of the article, first 100 words of the article and the whole article itself were used as well as different sets of stop-words. The final CNN model achieved accuracy of 85% on the test set.

## CNN

CNNs are mostly used in image analysis, but they can also be used for processing text. The main idea behind convolutional layers is that they act as feature extractors by using filters that learn to pay attention to specific features. The CNN model was based on one of the models used in the labs of the LTAT.01.001 Natural language processing course, which in turn was based on [this](https://github.com/bentrevett/pytorch-sentiment-analysis/blob/master/4%20-%20Convolutional%20Sentiment%20Analysis.ipynb) tutorial.

The first step was preprocessing ang extracting vectors. Stanza’s pipeline was used to tokenize the text and then the tokens were mapped to pretrained vectors from [here](https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.et.300.vec.gz). Only the 50 000 most frequent vectors were used. The CNN model consists of an embedding layer, convolutional layer, pooling layer, dropout and a linear layer followed by the softmax function (figure 1). Adam was used as the optimizer and cross entropy was used for loss.

![CNN architecture](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/cnn_architecture.png)

_Figure 1. CNN architecture_

The data was split to training and testing set so that 20% was used for testing and 80% for training out of which in turn 30% was used for validation. Since the dataset was quite large, only a small sample was used to try out different models, namely up to 1000 articles from each news portal. Different models were created that used different parts of the article as inputs. For example the title, the first 100 words of an article and the whole article itself. The authors also tested two different vocabulary sizes (25 000 and 50 000) and two different sets of stop words. The first set was created by the authors by taking the 200 most frequent words from a dataset of around 60 000 articles and the second set of stop-words was a general one for Estonian from [here](https://datadoi.ee/handle/33/78). The accuracies, F1-scores and losses of these models on a test-set are presented on figure 2. All these models were trained for 10 epochs.

![Accuracies, F1-scores and losses](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/model_acc_f1_loss.png)

_Figure 2. Accuracies, F1-scores and losses of different models_

As can also be seen from the figure, predicting the portal based on just the title didn't give good results. The first 100 words as input achieved accuracy 61%. Using the most frequent words from the articles as stop-words also brought down the accuracy to 55%. Using general stop-words got the best accuracy on the test-set, around 79%, but it was very close to using no stop-words at all (accuracy 78%). There didn't seem to be much difference between the used vocabulary size, the difference in accuracy was less than 1% for vocabulary sizes 25 000 and 50 000. The model with no stop-words and a vocabulary of 50 000 words was chosen as the final model, which was trained on a larger dataset with up to 10 000 articles from each news portal (around 60 000 in total). A graph of training and validation accuracies and losses is presented on figure 3.

![Training accuracy and loss](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/training_accuracy_loss.png)

_Figure 3. Training accuracy and loss_

This final model achieved accuracy of 90% on the training set and around 85% on the test set. The F1-score for this model was 0.849. The confusion matrix of this model on the test set is on figure 4.

![Confusion matrix of the final model on the test set](https://github.com/kristiinakeps/est-news-portal-classification/blob/master/images/cnn_10000.png)

_Figure 4. Confusion matrix of the final model on the test set_

As can be seen from the confusion matrix, the model did a relatively good job of distinguishing articles from different news portals. Since there were very little articles from Õhtuleht, none of them have made it to the test set. It might have been a better idea to leave out Õhtuleht, since with so litte data it probably just added some noise to the dataset. Uued Uudised was classified perfectly, for other news portals, there were a few mistakes. For example the model mixed up articles form Postimees and Elu24, maybe due to the fact that Elu24 is technically a part of Postimees and that might lead to somewhat similar style.

## EstBERT

Due to the success of BERT and transformers in natural language processing tasks, the authors decided to also try out EstBERT for the news portal classification task. After training for 3 epochs on the smaller dataset (up to 1000 articles from each news portal) the model achieved accuracy of 67% on the test set and a F1-score of 0.67. However training one epoch took 1.5 hours and running validation another 15 minutes. The maximum length of the encoded text was set to 128, since Google Colab was used to run the notebooks and higher maximum length resulted in the notebook running out of memory and crashing. Due to the long training time and memory constraints, the authors decided to focus more on the previously discussed CNN model.

##

A CNN model where no stop-words were removed and the vocabulary size was set to 50 000 was one of the best on a small sample of data. This model was then trained for 10 epochs on a larger dataset that contained up to 10 000 articles from each news portal. This model achieved accuracy of 85% on the test set, but with a even larger dataset the result might be even better. 