```
ai-ml-engineering-journey/
│
├── 00_Orientation/
│ └── README.md
│ # Purpose: Defines goals, rules, tools, and learning philosophy.
│
├── 01_Mathematics/
│ # Purpose: Build strong mathematical foundations for ML and DL.
│ ├── Linear_Algebra/ # Purpose: Provide the vector and matrix foundation required to represent data, transformations, and model parameters in ML and DL.
│     ├── 01_vectors.py
│     ├── 02_matrices.py
│     ├── 03_matrix_multiplication.py
│     ├── 04_dot_product.py
│     ├── 05_norms_distance.py
│     ├── 06_projections.py
│     ├── 07_rank_independence.py
│     ├── 08_eigenvectors.py
│     ├── 09_svd.py
│     ├── 10_pseudoinverse.py
│     ├── 11_pca_from_scratch.py
│
│ ├── Calculus/ # Purpose: Core calculus needed for ML, DL, and optimization.
│   ├── 01_derivatives.ipynb
│   ├── 02_partial_derivatives.ipynb
│   ├── 03_chain_rule.ipynb
│   ├── 04_gradients.ipynb
│   ├── 05_optimization_gradient_descent.ipynb
│   ├── 06_loss_functions_derivatives.ipynb
│   ├── 07_backpropagation_math.ipynb
│   └── 08_calculus_summary.ipynb

│ ├── Probability_Statistics/
│ └── Discrete_Math/
│
├── 02_Python_Foundations/
│ # Purpose: Data handling and numerical computing for ML.
│ ├── Core Python
│ ├── NumPy
│ ├── Pandas
│ └── Visualization( matplotlib )
│
├── 03_Machine_Learning/
│ # Purpose: Classical ML with theory + from-scratch implementations.
│ ├── 01_Machine_Learning_Fundamentals/
│ ├── 02_Feature_Engineering/
│ ├── 03_Scikit_Learn/
| ├── 04_Core_Algorithms/
│   ├── 01_Supervised_Learning/
│   │   ├── 01_Linear_Models/
│   │   │   ├── Linear_Regression/
│   │   │   ├── Ridge_Regression/
│   │   │   ├── Lasso_Regression/
│   │   │   └── ElasticNet/
│   │   │
│   │   ├── 02_Classification/
│   │   │   ├── Logistic_Regression/
│   │   │   ├── KNN/
│   │   │   └── Naive_Bayes/
│   │   │       ├── Gaussian_Naive_Bayes/
│   │   │       ├── Multinomial_Naive_Bayes/
│   │   │       └── Bernoulli_Naive_Bayes/
│   │   │
│   │   ├── 03_Tree_Based/
│   │   │   └── Decision_Tree/
│   │   │
│   │   ├── 04_SVM/
│   │   │   ├── Linear_SVM/
│   │   │   ├── Kernel_SVM/
│   │   │   └── Advanced/
│   │   │       ├── Soft_Margin/
│   │   │       └── Kernel_Tricks/
│   │   │
│   │   └── 05_Ensemble_Learning/
│   │       ├── Bagging/
│   │       │   └── Random_Forest/
│   │       ├── Voting/
│   │       └── Boosting/
│   │           ├── AdaBoost/
│   │           ├── Gradient_Boosting/
│   │           ├── XGBoost/
│   │           ├── LightGBM/
│   │           └── CatBoost/
│   │
│   ├── 02_Unsupervised_Learning/
│   │   ├── 01_Clustering/
│   │   │   ├── KMeans/
│   │   │   ├── Hierarchical/
│   │   │   └── DBSCAN/
│   │   │
│   │   ├── 02_Dimensionality_Reduction/
│   │   │   ├── PCA/
│   │   │   ├── tSNE/
│   │   │   ├── UMAP/
│   │   │   └── Advanced/
│   │   │       ├── Autoencoders/
│   │   │       └── Manifold_Learning/
│   │   │
│   │   └── 03_Anomaly_Detection/
│   │       ├── Isolation_Forest/
│   │       ├── OneClass_SVM/
│   │       ├── LOF/
│   │       └── Autoencoder_Anomaly/
│   │
│   └── 03_Reinforcement_Learning/
│       ├── Fundamentals/
│       │   ├── Agent_Environment/
│       │   ├── Reward_System/
│       │   └── Markov_Decision_Process/
│       │
│       ├── Value_Based/
│       │   ├── Q_Learning/
│       │   └── Deep_Q_Network/
│       │
│       ├── Policy_Based/
│       │   ├── Policy_Gradient/
│       │   └── REINFORCE/
│       │
│       └── Actor_Critic/
│           ├── A2C/
│           └── PPO/
│
├── 05_Advanced_ML_Topics/
│   ├── Probabilistic_Models/
│   │   ├── Hidden_Markov_Model/
│   │   └── Bayesian_Network/
│   │
│   └── Recommendation_Systems/
│       ├── Collaborative_Filtering/
│       ├── Content_Based/
│       └── Matrix_Factorization/
│
├── 06_Advanced_ML_Concepts/
│
│   ├── Hyperparameter_Optimization/
│   │   ├── Grid_Search.md
│   │   ├── Random_Search.md
│   │   ├── Bayesian_Optimization.md
│
│   ├── Model_Evaluation_Validation/
│   │   ├── Cross_Validation.md
│   │   ├── Stratified_Sampling.md
│   │   ├── TimeSeries_Split.md
│   │   ├── Nested_CV.md
│
│   ├── Imbalanced_Data_Handling/
│   │   ├── SMOTE.md
│   │   ├── Class_Weights.md
│   │   ├── Threshold_Tuning.md
│
│   ├── Ensemble_Theory/
│   │   ├── Bagging_vs_Boosting.md
│   │   ├── Stacking.md
│   │   ├── Blending.md
│   │   ├── Voting.md
│
│   ├── Interpretability/
│   │   ├── Feature_Importance.md
│   │   ├── SHAP.md
│   │   ├── LIME.md
│   │   ├── PDP.md
│
│   ├── Model_Selection/
│   │   ├── Bias_Variance_Decision.md
│   │   ├── Metric_Selection.md
│   │   ├── Statistical_Testing.md
│   │
│   ├── Scaling_ML/
│       ├── Large_Data_Training.md
│       ├── Online_Learning.md
│       ├── Distributed_Training.md
│       ├── Memory_vs_Compute.md
│
├── 07_Model_Evaluation_Validation/
│
│   ├── 01_Regression_Metrics/
│   │   ├── 01_MAE.md
│   │   ├── 02_MSE.md
│   │   ├── 03_RMSE.md
│   │   ├── 04_R2_Score.md
│   │   ├── 05_Adjusted_R2.md
│
│   ├── 02_Classification_Metrics/
│   │   ├── Accuracy.md
│   │   ├── Precision.md
│   │   ├── Recall.md
│   │   ├── F1_Score.md
│   │   ├── ROC_AUC.md
│   │   ├── Confusion_Matrix.md
│
│   ├── 03_Validation_Techniques/
│       ├── Train_Test_Split.md
│       ├── Cross_Validation.md
│       ├── KFold.md
│       ├── Stratified_KFold.md
│
├── 08_Optimization/
│
│   ├── Gradient_Descent/
│   │   ├── Batch_Gradient_Descent.md
│   │   ├── Stochastic_Gradient_Descent.md
│   │   ├── MiniBatch_Gradient_Descent.md
│
│   ├── Optimization_Algorithms/
│   │   ├── Momentum.md
│   │   ├── AdaGrad.md
│   │   ├── RMSProp.md
│   │   ├── Adam.md
│
│   ├── Regularization/
│       ├── Ridge.md
│       ├── Lasso.md
│       ├── ElasticNet.md
|
├── 04_Deep_Learning/
│   # Purpose: Build neural-network foundations, understand deep learning architectures,
│   # and implement them using PyTorch/TensorFlow and Keras.
│
│   ├── 00_Fundamentals/
│   │   ├── 01_Introduction/
│   │   ├── 02_Deep_Learning_vs_ML/
│   │   ├── 03_Tensors/
│   │   └── 04_Neural_Network_Overview/
│   │
│   ├── 01_Neural_Network_Foundations/
│   │   ├── 01_Perceptron/
│   │   ├── 02_MLP/
│   │   ├── 03_Forward_Propagation/
│   │   ├── 04_Backpropagation/
│   │   ├── 05_Loss_Functions/
│   │   └── 06_Activation_Functions/
│   │
│   ├── 02_Neural_Network_Training/
│   │   ├── 01_Gradient_Descent/
│   │   ├── 02_Optimizers/
│   │   │   ├── SGD/
│   │   │   ├── Momentum/
│   │   │   ├── RMSProp/
│   │   │   └── Adam/
│   │   ├── 03_Weight_Initialization/
│   │   ├── 04_Vanishing_Exploding_Gradients/
│   │   ├── 05_Batch_Normalization/
│   │   ├── 06_Dropout/
│   │   └── 07_Hyperparameter_Tuning/
│   │
│   ├── 03_ANN_Practical/
│   │   ├── 01_Classification/
│   │   ├── 02_Regression/
│   │   └── 03_Functional_API
│   │
│   ├── 04_CNN/
│   │   ├── 01_CNN_Fundamentals/
│   │   ├── 02_Convolution/
│   │   ├── 03_Padding_Stride/
│   │   ├── 04_Pooling/
│   │   ├── 05_CNN_Architecture/
│   │   ├── 06_Regularization_Augmentation/
│   │   ├── 07_Transfer_Learning/
│   │   ├── 08_Visualization/
│   │   └── 09_Projects/
│   │
│   ├── 05_RNN/
│   │   ├── 01_Sequence_Data/
│   │   ├── 02_RNN_Fundamentals/
│   │   ├── 03_Forward_Backward_Pass/
│   │   ├── 04_BPTT/
│   │   ├── 05_Vanishing_Gradient/
│   │   └── 06_Projects/
│   │
│   ├── 06_LSTM_GRU/
│   │   ├── 01_LSTM/
│   │   ├── 02_GRU/
│   │   ├── 03_LSTM_vs_GRU/
│   │   └── 04_Projects/
│   │
│   ├── 07_Encoder_Decoder/
│   │   ├── 01_Seq2Seq/
│   │   ├── 02_Encoder_Decoder_Architecture/
│   │   ├── 03_Attention/
│   │   └── 04_Projects/
│   │
│   ├── 08_Autoencoders/
│   │   ├── 01_Autoencoder/
│   │   ├── 02_Denoising_Autoencoder/
│   │   ├── 03_Variational_Autoencoder/
│   │   └── 04_Projects/
│   │
│   └── 09_PyTorch/
│       ├── 01_Tensors/
│       ├── 02_Autograd/
│       ├── 03_Datasets_DataLoaders/
│       ├── 04_NN_Module/
│       ├── 05_Training_Loop/
│       ├── 06_Optimizers_Losses/
│       ├── 07_Model_Saving_Loading/
│       ├── 08_GPU_Training/
│       └── 09_Inference/
│
├── 05_Computer_Vision/
│ # Purpose: Visual data understanding and representation learning.
│ ├── Image_Classification
│ ├── Object_Detection
│ └── Transfer_Learning
│
├── 06_NLP/
│ # Purpose: Language modeling and sequence learning.
│ ├── Text_Preprocessing
│ ├── Embeddings
│ └── Transformers
│
├── 07_LLMs/
│ # Purpose: Large Language Model internals and applications.
│ ├── Transformer_From_Scratch
│ ├── Fine_Tuning
│ └── Inference_Pipeline
│
├── 08_MLOps/
│ # Purpose: Production-grade ML systems.
│ ├── Docker
│ ├── MLflow
│ ├── CI_CD
│ └── Deployment
│
├── 09_Research_Implementations/
│ # Purpose: Reproducing and understanding influential AI papers.
│ ├── Attention_Is_All_You_Need
│ ├── BERT
│ └── YOLOv8
│
├── 10_Projects/
│ # Purpose: Full ML systems from data ingestion to deployment.
│ ├── Recommender_System
│ ├── AI_Chatbot
│ └── Production_ML_System
│
├── docs/
│ # Purpose: High-level documentation and reflection.
│ ├── Learning_Log.md
│ └── Interview_Notes.md
│
├── requirements.txt
├── .gitignore
└── README.md

```