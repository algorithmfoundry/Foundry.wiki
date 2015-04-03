This is a list of the machine learning algorithms currently available in the Foundry. These algorithms are all implemented in Java and are designed to be used and built upon in applications and research. The algorithms are designed following a Java bean style where algorithm parameters and configuration are set via properties on an algorithm object. Training data is passed as input and a learned result is returned.

Is there an algorithm that you don't see on the list that you think is worth including in the Foundry? Let us know by [adding an issue](https://github.com/algorithmfoundry/Foundry/issues?state=open) with a description, or by voting on an existing one. Or better yet, [contribute one](https://github.com/algorithmfoundry/Foundry/pulls).

## Supervised Learning
Supervised learning algorithms take input-output pairs to train a function that attempts generalize to produce outputs for new and unseen inputs. 

### Batch Supervised Learning
Batch supervised learning is the most typical kind of machine learning algorithm. They are given a collection of labeled examples, represented as [input-output pairs](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/data/InputOutputPair.java), and apply a learning algorithm to create a function that can generalize to new inputs. These algorithms can be used on their own or combined into [ensembles](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble).

  * [AdaBoost](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/AdaBoost.java)
  * [Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/BaggingCategorizerLearner.java) and [Balanced Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/CategoryBalancedBaggingLearner.java)
  * [Bayesian Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/BayesianLinearRegression.java) and [Bayesian Robust Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/BayesianRobustLinearRegression.java)
  * [Decision Tree](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/CategorizationTreeLearner.java)
  * [Factorization Machine](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/factor/machine)
  * [IVoting](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/IVotingCategorizerLearner.java) and [Balanced IVoting](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/CategoryBalancedIVotingLearner.java)
  * [Kernel Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/KernelBasedIterativeRegression.java)
  * [Gaussian Process Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/GaussianProcessRegression.java)
  * [Naive Bayes](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/bayes/VectorNaiveBayesCategorizer.java)
  * [Nearest Neighbor](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/nearest/NearestNeighbor.java) and [K-Nearest Neighbor](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/nearest/KNearestNeighbor.java)
  * [Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LinearBasisRegression.java) and [Multivariate Linear Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/MultivariateLinearRegression.java)
  * [Locally-weighted Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LocallyWeightedFunction.java)
  * [Logistic Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LogisticRegression.java)
  * [Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Perceptron.java)
  * [Random Forests](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/RandomSubVectorThresholdLearner.java)
  * [Regression Tree](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/tree/RegressionTreeLearner.java)
  * [Robust Regression](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/KernelWeightedRobustRegression.java)
  * [Support Vector Machine](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/categorization/KernelBinaryCategorizer.java) via [Sequential Minimal Optimization (SMO)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/SequentialMinimalOptimization.java), [Successive Overrelaxation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/SuccessiveOverrelaxation.java), and [Primal Estimated Sub-Gradient Solver (PEGASOS)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/svm/PrimalEstimatedSubGradient.java) with a variety of [kernels](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/kernel)

### Incremental Supervised Learning

These are supervised algorithms that can learn incrementally from a stream of data, commonly called online learning. Many have both linear and [kernel](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/kernel) forms.

  * [Adaptive Regularization of Weights (AROW)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/confidence/AdaptiveRegularizationOfWeights.java)
  * [Adatron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/KernelAdatron.java)
  * [Aggressive Relaxed Online Maximum Margin Algorithm (AROMMA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/AggressiveRelaxedOnlineMaximumMarginAlgorithm.java)
  * [Ballseptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Ballseptron.java)
  * [Confidence Weighted Linear Classification](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/confidence/ConfidenceWeightedDiagonalDeviationProject.java)
  * [Forgetron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Forgetron.java)
  * [Margin Infused Relaxed Algorithm (MIRA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineBinaryMarginInfusedRelaxedAlgorithm.java)
  * [Online Bagging](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/ensemble/OnlineBaggingCategorizerLearner.java)
  * [Online Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlinePerceptron.java)
  * [Online Voted Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineVotedPerceptron.java)
  * [Passive-Aggressive Perceptron (PA-I and PA-II)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlinePassiveAggressivePerceptron.java)
  * [Projectron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Projectron.java)
  * [Ramp Loss Passive-Aggressive Perceptron (PA^R)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineRampPassiveAggressivePerceptron.java)
  * [Relaxed Online Maximum Margin Algorithm (ROMMA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/RelaxedOnlineMaximumMarginAlgorithm.java)
  * [Shifting Perceptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/OnlineShiftingPerceptron.java)
  * [Stoptron](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/kernel/Stoptron.java)
  * [Winnow](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/perceptron/Winnow.java)

## Unsupervised Learning

The unsupervised learning algorithms can be used with data that is not labeled, to find and use patterns in the data. Clustering algorithms are usually dependent on using a provided [distance metric](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/distance). Mixture models can also be created from different [statistical distributions](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/distribution).

  * [Affinity Propagation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/AffinityPropagation.java)
  * [Dirichlet Process Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/DirichletProcessClustering.java)
  * [Dirichlet Process Mixture Model](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/DirichletProcessMixtureModel.java)
  * [Generalized Hebbian Algorithm](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/GeneralizedHebbianAlgorithm.java)
  * [Hidden Markov Model](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/hmm/BaumWelchAlgorithm.java)
  * [Hierarchical Agglomerative Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/AgglomerativeClusterer.java)
  * [Gaussian Mixture Model](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/distribution/MixtureOfGaussians.java)
  * [K-Means Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/KMeansFactory.java) and [Generalized Expectation Maximization Hard Assignment Clustering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/KMeansClusterer.java) 
  * [Partitional Custering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/clustering/PartitionalClusterer.java)
  * [Markov Chain](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/hmm/MarkovChain.java)
  * [Principal Components Analysis (PCA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/PrincipalComponentsAnalysis.java) and [Kernel Principal Components Analysis](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/KernelPrincipalComponentsAnalysis.java)
  * [Thin Singular Value Decomposition](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/pca/ThinSingularValueDecomposition.java)

## Optimization Algorithms for Learning

General optimization methods can usually work with a variety of learned function types. A common one would be a [Generalized Linear Model (GLM)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/vector/GeneralizedLinearModel.java) or [Neural Network](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/vector/ThreeLayerFeedforwardNeuralNetwork.java) that can be used with various [activation functions](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/function/scalar).

 * [Broyden-Fletcher-Goldfarb-Shanno (BFGS)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerBFGS.java)
 * [Conjugate Gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerConjugateGradient.java)
 * [Davidon-Flecher-Powell (DFP)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerDFP.java)
 * [Direction Set (Powell's Method)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerDirectionSetPowell.java)
 * [Downhill Simplex (Nelder-Mead)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerNelderMead.java)
 * [Fletcher-Revees conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerFletcherReeves.java)
 * [Fletcher Xu Hybrid Estimation](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/FletcherXuHybridEstimation.java)
 * [Gauss-Newton](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/GaussNewtonAlgorithm.java)
 * [Genetic Algorithms](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/genetic/GeneticAlgorithm.java)
 * [Gradient Descent](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerGradientDescent.java)
 * [Least-squares](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LeastSquaresEstimator.java)
 * [Levenberg Marquardt](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/regression/LevenbergMarquardtEstimation.java)
 * [Liu-Storey conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerLiuStorey.java)
 * [Polack-Ribiere conjugate gradient](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/minimization/FunctionMinimizerPolakRibiere.java)
 * [Root Finding](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/root)
 * [Simulated Annealing](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/annealing/SimulatedAnnealer.java)

## Statistical Modeling Algorithms for Learning
These algorithms are in the [statistics packages](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/statistics) and can be used with a variety of [distributions](https://github.com/algorithmfoundry/Foundry/tree/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/distribution).

* [Importance Sampling](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/ImportanceSampling.java)
* [Kalman Filtering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/KalmanFilter.java)
* [Markov Chain Monte Carlo (MCMC)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/MarkovChainMonteCarlo.java)
* [Monte Carlo Integration](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/montecarlo/MonteCarloIntegrator.java)
* [Metropolis Hastings](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/MetropolisHastingsAlgorithm.java)
* [Particle Filtering](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/ParticleFilter.java) and [Sampling Importance Resampling Particle Filter](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/SamplingImportanceResamplingParticleFilter.java)
* [Rejection Sampling](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/statistics/bayesian/RejectionSampling.java)

## Topic Detection Algorithms
These are algorithms in the Text package that are typically used for topic detection.

* [Latent Semantic Analysis (LSA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/TextCore/Source/gov/sandia/cognition/text/topic/LatentSemanticAnalysis.java)
* [Latent Dirichlet Allocation (LDA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/TextCore/Source/gov/sandia/cognition/text/topic/LatentDirichletAllocationVectorGibbsSampler.java)
* [Probabilistic Latent Semantic Analysis (pLSA)](https://github.com/algorithmfoundry/Foundry/blob/master/Components/TextCore/Source/gov/sandia/cognition/text/topic/ProbabilisticLatentSemanticAnalysis.java)

## Baseline Learners
These are just simple baseline learners that others can be [compared against](https://github.com/algorithmfoundry/Foundry/blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/experiment/LearnerComparisonExperiment.java).

 * [Mean](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/baseline/MeanLearner.java)
 * [Most Frequent](../blob/master/Components/LearningCore/Source/gov/sandia/cognition/learning/algorithm/baseline/MostFrequentLearner.java)