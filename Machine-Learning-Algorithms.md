Here is a list of the machine learning algorithms available in the Foundry. These algorithms are all implemented in Java and are designed to be used in applications and extended for research.

## Supervised Learning
Supervised learning algorithms take input-output pairs to train a function that attempts generalize to produce outputs for new and unseen inputs. 

### Batch Supervised Learning

  * [Naive Bayes](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/bayes/VectorNaiveBayesCategorizer.java)
  * [AdaBoost](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/AdaBoost.java)
  * [Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/BaggingCategorizerLearner.java) and [Balanced Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/CategoryBalancedBaggingLearner.java)
  * [Decision Tree](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/CategorizationTreeLearner.java)
  * [IVoting](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/IVotingCategorizerLearner.java) and [Balanced IVoting](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/CategoryBalancedIVotingLearner.java)
  * [Nearest Neighbor](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/nearest/NearestNeighbor.java)
  * [K-Nearest Neighbor](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/nearest/KNearestNeighbor.java)
  * [Kernel Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/KernelBasedIterativeRegression.java)
  * [Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LinearBasisRegression.java) and [Multivariate Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/MultivariateLinearRegression.java)
  * [Locally-weighted Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LocallyWeightedFunction.java)
  * [Logistic Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LogisticRegression.java)
  * [Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Perceptron.java)
  * [Random Forests](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/RandomSubVectorThresholdLearner.java)
  * [Regression Tree](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/RegressionTreeLearner.java)
  * [Robust Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/KernelWeightedRobustRegression.java)
  * [Support Vector Machine](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/categorization/KernelBinaryCategorizer.java) via [Sequential Minimal Optimization (SMO)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/SequentialMinimalOptimization.java), [Successive Overrelaxation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/SuccessiveOverrelaxation.java), and [Primal Estimated Sub-Gradient Solver (PEGASOS)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/PrimalEstimatedSubGradient.java) with a variety of [kernels](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/kernel)

### Incremental Supervised Learning

These are supervised algorithms that can learn incrementally from a stream of data, commonly called online learning. Many have both linear and kernel forms.

  * [Adaptive Regularization of Weights (AROW)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/confidence/AdaptiveRegularizationOfWeights.java)
  * [Adatron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/KernelAdatron.java)
  * [Aggressive Relaxed Online Maximum Margin Algorithm (AROMMA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/AggressiveRelaxedOnlineMaximumMarginAlgorithm.java)
  * [Ballseptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Ballseptron.java)
  * [Confidence Weighted Linear Classification](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/confidence/ConfidenceWeightedDiagonalDeviationProject.java)
  * [Forgetron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Forgetron.java)
  * [Margin Infused Relaxed Algorithm (MIRA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineBinaryMarginInfusedRelaxedAlgorithm.java)
  * [Online Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/OnlineBaggingCategorizerLearner.java)
  * [Online Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlinePerceptron.java)
  * [Passive-Aggressive Perceptron (PA-I and PA-II)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlinePassiveAggressivePerceptron.java)
  * [Projectron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Projectron.java)
  * [Ramp Loss Passive-Aggressive Perceptron (PA^R)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineRampPassiveAggressivePerceptron.java)
  * [Shifting Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineShiftingPerceptron.java)
  * [Stoptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Stoptron.java)
  * [Online Voted Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineVotedPerceptron.java)
  * [Relaxed Online Maximum Margin Algorithm (ROMMA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/RelaxedOnlineMaximumMarginAlgorithm.java)
  * [Winnow](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Winnow.java)

## Unsupervised Learning

The unsupervised learning algorithms are used with data that is not labeled. Clustering algorithms are usually dependent on using a provided [distance metric](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/distance).

  * [Affinity Propagation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/AffinityPropagation.java)
  * [Hierarchical Agglomerative Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/AgglomerativeClusterer.java)
  * [Dirichlet Process Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/DirichletProcessClustering.java)
  * [K-Means Clustering] (https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/KMeansClusterer.java) 
  * [Partitional Custering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/PartitionalClusterer.java)
  * [Hidden Markov Model](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/hmm/BaumWelchAlgorithm.java)
  * [Markov Chain](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/hmm/MarkovChain.java)
  * [Thin Singular Value Decomposition](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/ThinSingularValueDecomposition.java)
  * [Principal Components Analysis (PCA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/PrincipalComponentsAnalysis.java)
  * [Kernel Principal Components Analysis](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/KernelPrincipalComponentsAnalysis.java)
  * [Generalized Hebbian Algorithm](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/GeneralizedHebbianAlgorithm.java)

## Optimization Algorithms for Learning

General optimization methods can usually work with a variety of learned function types. A common one would be a [Generalized Linear Model (GLM)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/vector/GeneralizedLinearModel.java) or [Neural Network](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/vector/ThreeLayerFeedforwardNeuralNetwork.java) that can be used with various [activation functions](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/scalar).

 * [Broyden-Fletcher-Goldfarb-Shanno (BFGS)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerBFGS.java)
 * [Conjugate Gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerConjugateGradient.java)
 * [Fletcher Xu Hybrid Estimation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/FletcherXuHybridEstimation.java)
 * [Davidon-Flecher-Powell (DFP)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerDFP.java)
 * [Direction Set (Powell's Method)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerDirectionSetPowell.java)
 * [Fletcher-Revees conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerFletcherReeves.java)
 * [Gauss-Newton](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/GaussNewtonAlgorithm.java)
 * [Gradient Descent](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerGradientDescent.java)
 * [Least-squares](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LeastSquaresEstimator.java)
 * [Levenberg Marquardt](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LevenbergMarquardtEstimation.java)
 * [Liu-Storey conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerLiuStorey.java)
 * [Downhill Simplex (Nelder-Mead)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerNelderMead.java)
 * [Polack-Ribiere conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerPolakRibiere.java)
 * [Root Finding](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/root)
 * [Simulated Annealing](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/annealing/SimulatedAnnealer.java)
 * [Genetic Algorithms](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/genetic/GeneticAlgorithm.java)

## Baseline Learners
These are just simple baseline learners that can be compared against.

 * [Mean](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/baseline/MeanLeaner.java)
 * [Most Frequent](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/baseline/MostFrequentLearner.java)