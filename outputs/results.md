======================================================================
HISTGRADIENTBOOSTING HYPERPARAMETER TUNING
======================================================================

Training data:
X_train : (23591, 318)
y_train : (23591,)

Test data:
X_test  : (5898, 318)
y_test  : (5898,)

======================================================================
BASELINE REFERENCE
======================================================================
Baseline Accuracy : 0.8979
Baseline Macro F1 : 0.8992

======================================================================
STARTING RANDOMIZED SEARCH
======================================================================

CV folds          : 3
Random candidates : 20
Scoring           : Macro F1
Parallel jobs     : -1
Fitting 3 folds for each of 20 candidates, totalling 60 fits

======================================================================
SEARCH COMPLETE
======================================================================
Search time: 26.14 minutes

======================================================================
BEST HYPERPARAMETERS
======================================================================
min_samples_leaf    : 10
max_leaf_nodes      : 63
max_iter            : 300
max_depth           : 15
learning_rate       : 0.05
l2_regularization   : 1.0

Best CV Macro F1:
0.8886

======================================================================
TOP HYPERPARAMETER CONFIGURATIONS
======================================================================
 rank_test_score  mean_test_score  std_test_score  mean_train_score                                                                                                                               params
               1         0.888637        0.000921          0.964423    {'min_samples_leaf': 10, 'max_leaf_nodes': 63, 'max_iter': 300, 'max_depth': 15, 'learning_rate': 0.05, 'l2_regularization': 1.0}
               2         0.887767        0.001943          0.960489    {'min_samples_leaf': 30, 'max_leaf_nodes': 63, 'max_iter': 200, 'max_depth': 15, 'learning_rate': 0.05, 'l2_regularization': 0.5}
               3         0.887742        0.000456          0.963508    {'min_samples_leaf': 10, 'max_leaf_nodes': 31, 'max_iter': 300, 'max_depth': 10, 'learning_rate': 0.15, 'l2_regularization': 1.0}
               4         0.887730        0.001183          0.962601    {'min_samples_leaf': 10, 'max_leaf_nodes': 63, 'max_iter': 500, 'max_depth': 10, 'learning_rate': 0.08, 'l2_regularization': 5.0}
               5         0.887675        0.001971          0.969981 {'min_samples_leaf': 75, 'max_leaf_nodes': 127, 'max_iter': 300, 'max_depth': None, 'learning_rate': 0.15, 'l2_regularization': 0.1}
               6         0.887582        0.001059          0.961235  {'min_samples_leaf': 20, 'max_leaf_nodes': 63, 'max_iter': 500, 'max_depth': None, 'learning_rate': 0.05, 'l2_regularization': 1.0}
               7         0.886873        0.001013          0.953054     {'min_samples_leaf': 20, 'max_leaf_nodes': 63, 'max_iter': 500, 'max_depth': 6, 'learning_rate': 0.15, 'l2_regularization': 5.0}
               8         0.886628        0.001158          0.955573     {'min_samples_leaf': 20, 'max_leaf_nodes': 31, 'max_iter': 300, 'max_depth': 15, 'learning_rate': 0.1, 'l2_regularization': 0.5}
               9         0.886606        0.001561          0.972944    {'min_samples_leaf': 20, 'max_leaf_nodes': 63, 'max_iter': 400, 'max_depth': 15, 'learning_rate': 0.15, 'l2_regularization': 0.1}
              10         0.886505        0.001662          0.949195    {'min_samples_leaf': 75, 'max_leaf_nodes': 63, 'max_iter': 400, 'max_depth': 10, 'learning_rate': 0.05, 'l2_regularization': 1.0}

Saved:
/kaggle/working/HGB_Hyperparameter_Search.csv

======================================================================
TRAINING BEST HGB MODEL
======================================================================
Training time: 64.82 seconds

======================================================================
FINAL TEST EVALUATION
======================================================================

Accuracy    : 0.9027
Macro F1    : 0.9035
Weighted F1 : 0.9038

Classification Report:
              precision    recall  f1-score   support

           0     0.9700    0.9493    0.9596       375
           1     0.9516    0.9582    0.9549      1005
           2     0.9935    0.9946    0.9941       929
           3     0.9355    0.8345    0.8821       991
           4     0.9431    0.9153    0.9290      1015
           5     0.8194    0.7912    0.8051       843
           6     0.7263    0.8892    0.7995       740

    accuracy                         0.9027      5898
   macro avg     0.9056    0.9046    0.9035      5898
weighted avg     0.9081    0.9027    0.9038      5898


======================================================================
IMPROVEMENT OVER BASELINE
======================================================================
Accuracy change : +0.0048
Macro F1 change : +0.0043
Baseline Macro F1 : 0.8992
Tuned Macro F1    : 0.9035

======================================================================
HGB TUNING COMPLETE
======================================================================
✓ Tuned model improved over baseline.
