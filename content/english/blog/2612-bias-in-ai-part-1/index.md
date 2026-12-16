---
title: "Bias in AI – Part I: The Illusion of Objectivity"
date: "2026-12-16"
draft: false
cover:
    # image img/example.jpg
    alt: 'Bias in AI – Part I: The Illusion of Objectivity'
    caption: 'Machines are true neutral, their creators are not.'
tags: ['AI', 'ML', 'Bias', 'RF']
categories: ['articles']
---

## Machines Are True Neutral, Their Creators Are Not

The potential of AI is obvious: a second Renaissance. With its assistance, it will be easier than ever to start a business. Moreover, AI can detect patterns and anomalies better than humans can, which can lead to better medical outcomes as a whole, perhaps catching cancer much earlier than humans are able to. All outcomes are highly dependent on the quality of the algorithms used. So they must be watched and pruned accordingly.

AI can trigger multiple forms of paradigm lock that will be difficult to get out of. By paradigm lock, I mean the inability to shift one’s perspective and mindset, usually due to a preexisting, and unconscious need for order. As AI assistants become ubiquitous, and we thereby become less likely to look up and verify answers, large sections of the population can be led astray, or manipulated.

{{< image src="images/Shapes.jpeg" caption="" alt="Shapes" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="Shapes"  webp="false" >}}

The root of these disastrous consequences is bias. Imagine the craziest person that you consider "other". Someone whose worldview is totally different to your own. Those aforementioned algorithms will very likely bring them to your screen, as that keeps you "engaged." Hold that image of them, or perhaps a recent video of them in your mind’s eye. You can be just as biased and deluded as them. Nobody believes that they are the bad guy. Everyone believes that they are rational and good.

In RF machine learning, bias can emerge from many sources:

* **Hardware Bias:** Models unintentionally learning the characteristics of the radio equipment used to capture signals
* **Environmental Bias:** Training data collected under specific conditions might not sufficiently represent other environments and contexts
* **Stimulation Bias:** Certain waveforms, modulation schemes or signal conditions being overrepresented during training, while others are underrepresented

These biases might remain hidden when models are evaluated using data collected under conditions close to those used for training. High accuracy doesn’t guarantee reliable real-world performance.

The way to be unbiased is to wholly admit that you can be that biased. “We tend to mistakenly think that we, but not others, form attitudes in a bias-free way. This stems from the bias blind spot, whereby we notice our own biases less than other people’s,” (Keeling, 2018). What we consider “objective reality” shifts. There are things held as perfectly fine now that will be seen as abhorrent in the future. Eating meat will likely be one of those things. Slavery was one of those things in the developed world. AI has the potential to amplify and worsen such preconceptions as it is created by engineers and developers who already hold them.

Bias is insidious, merely "removing" human bias by replacing human control with algorithmic control can still lead to biased outcomes as pre-existing values and biases are encoded into datasets, affecting modeling and performance. What is deemed the curse of dimensionality complicates this, as more complexity demands more data and computation, thereby making it hard to detect and fix faulty code and models.

## Why Algorithms Should Be Audited

An algorithm is a set of instructions for how a computer should complete a task. Or as Cathy O’Neil says, an algorithm is an “opinion embedded in mathematics.” They are used by organizations and companies to make decisions and distribute resources, based on gathered data. Algorithms can be exceptionally complex and expensive, having thousands of variables across millions of data points.

Therefore, our job as humans is to act as conduits for metacognition. In other words, remove erroneous connections and variables to improve data accuracy, speed up access, and minimize resource use. So why not add fairness and debiasing to that mix? There are currently few protections and regulations regarding data collection, algorithm auditing and transparency. Algorithms are largely opaque with no regulation. “Move fast and break things” has actually been move faster than regulators can act and break established norms. Would you not want a neutral third party to audit algorithms for the following scenarios?

* Hands-free cruise control, so an automotive manufacturer pressed to reach a quarterly mark does not overpromise to have their stock rise, leading to a crash because users were led to believe they did not need to use their hands while driving.
* Determining mortgage interest rates without flagging individuals based on erroneous or prejudiced data, which results in higher monthly payments.

Algorithms are already working, predicting what will keep you online and engaged. That is not the same thing as what is truthful or helpful to you. Your attention is being harvested like precious metals in a mine to make companies money, rather than steer you towards better values, both on an individual and societal level. The highest value creation will come from companies that take the current opportunity that is aligned with our higher natures. Companies that steer users towards content they want to see and engage with that is still truthful, educational, and non-inflammatory. Companies should be accountable for all outcomes, rather than merely handwaving negative outcomes away as glitches.

It is not easy to create fair algorithms nor is it easy to properly define what fairness is. The words we use carry within them content and historical baggage. The etymology of certain words can carry within them entire stories, and with them certain biases and framing.

Just listen to a language you are not fluent in and try to understand; it is difficult and you must often think about each word individually to remember what it means. The brain processing you are using to read these very words is so seamless that you take it for being the truth and reality, when it is not. You do not examine or question the individual words used because they are familiar and understandable. Caliskan writes “there is a common misconception that algorithms automatically result in unbiased decisions. While it may appear like algorithms are unbiased calculations because they take in objective points of reference and provide a standard outcome, there remain many problems with those inputs and the outputs.” When something is effortless for us to understand and agrees with our worldview, it is easy to think of it as correct, when in reality we must review the preconceptions inherited by these algorithms from their training data just as we must examine the biases built into our everyday language.

{{< image src="images/Press.jpeg" caption="" alt="Press" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="Press"  webp="false" >}}

Many algorithms are unable to be deeply analyzed because their underlying structures are kept hidden by companies for multiple reasons:

* Corporate or state secrets;
* Undereducated or compromised auditors;
* The inherent complexity of the black-box models.

Algorithms codify, hide and amplify the current paradigm, which currently has deep existing inequalities that have been the basis for political strife and revolution. How things are now are not how they ought to be. Across history, the good times and "progress" has been marked by openness and things getting more fair, that is open paths of vertical development (e.g., social mobility), or equality of opportunity, as commonly termed now. Therefore, it is reasonable to say companies that design and employ algorithms should attempt to make them more fair, equal, and open as that can contribute towards creating a better society.

So what is fairness? There are two kinds, individual fairness and group fairness.

* **Individual fairness** requires an ML model to produce similar predictive outcomes for similar individuals;
* **Group fairness** requires an ML model to treat different groups equally.

Accounting for group fairness within an algorithm divides things into the privileged and non-privileged, marked by protected attributes, such as race and gender. Chen et al. write that software engineers tend to regard fairness as a bug, to be fixed, with varying methods of effectiveness. “There is a widespread belief in the research community that bias mitigation methods often improve fairness at the cost of ML performance (e.g., accuracy), known as ‘fairness-performance trade-off’. An effective bias mitigation method should improve fairness without decreasing ML performance too much – balancing the two is key. Accounting for fairness is needed to create a useful algorithm, yet fixating on it will defeat the purpose if the algorithm can no longer produce accurate results. Their study revealed the following:

* All bias mitigation methods decrease machine learning performance by 42–66%. It is imperative to track a diverse set of relevant performance metrics to capture all drops in performance.
* Tested mitigation methods improved fairness in 46% of scenarios, while causing a decrease in both fairness and ML performance in 25% of scenarios.

“The effectiveness of existing bias mitigation methods is affected by tasks, models, the choice of protected attributes, and the set of metrics used to measure fairness and ML performance; there is no bias mitigation method that can achieve the best trade-off in all the scenarios” (emphasis is mine). Both context and awareness of how ML models are constructed are needed to achieve optimal outcomes, which necessitates openness and interdisciplinary collaboration.

There is often a black box in how ML models handle decision making and valuation, “which means that while we may know what goes into the computer for processing and what the outcome is, there are currently no external auditing systems or regulations for assessing what happens to the data during processing” (Institute, 2020).

Algorithms do not remove bias but reflect them. Current paradigms and standards, regardless of fairness, will be embedded into data without mindful pruning. To account for this and not have widespread paradigm lock, laws will need to catch up to the digital realm. Moreover, bias lessens the usefulness of the algorithm itself, which will be touched upon later. As such, companies should be just as inclined to create fair algorithms as lawmakers are.

## Reliable Radio Intelligence

In RF machine learning, the same principles of algorithmic bias apply. Datasets used to train models are shaped by human decisions about what to capture, measure, generate and label. These decisions influence how a model interprets the spectrum and can introduce systematic distortions into its predictions.

As AI becomes increasingly integrated into wireless communications, spectrum monitoring, satellite systems and autonomous platforms, understanding what sources a model has learned from becomes as important as evaluating its performance. A model may produce consistent and seemingly accurate results while reflecting biases already present in the training data.

{{< image src="images/RF.jpeg" caption="" alt="RF" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="RF"  webp="false" >}}

At Qoherent, we approach radio intelligence with the understanding that the quality of a machine learning model is closely tied to the quality and representativeness of its training data. Through our Radio Intelligence Apps (RIA), engineers can capture and synthesize RF signals, curate and inspect datasets, and develop, train and evaluate machine learning models. These capabilities help engineers explore how training data influences model behavior and performance. Building reliable models requires a critical understanding of the data they learn from, the decisions that shape this training data, and how these influence the way such models interpret the RF spectrum.

In the second article, we examine how bias manifests in training data, how feedback loops can degrade model reliability, and what practical steps can help mitigate these risks.

## Bibliography

* Agrawal, A., Gans, J., & Goldfarb, A. (2018). *Prediction Machines: The Simple Economics of Artificial Intelligence*. Harvard Business Review Press.
* Angwin, J., Scheiber, N., & Tobin, A. (2017, December 20). Facebook Job Ads Raise Concerns About Age Discrimination. Retrieved from <https://www.nytimes.com/2017/12/20/business/facebook-job-ads.html>
* Angwin, J., Tobin, A., & Varner, M. (2017, May 21). Facebook (Still) Letting Housing Advertisers Exclude Users by Race. Retrieved May 12, 2024, from <https://www.propublica.org/article/facebook-advertising-discrimination-housing-race-sex-national-origin>
* Binns, R. (2017). Fairness in Machine Learning: Lessons from Political Philosophy. doi:10.48550/ARXIV.1712.03586
* Bostrom, N. (2014, September 1). *Superintelligence: Paths, Dangers, Strategies*. Oxford University Press.
* Caliskan, A. (2021, May 10). Detecting and mitigating bias in natural language processing. Retrieved from <https://www.brookings.edu/articles/detecting-and-mitigating-bias-in-natural-language-processing/>
* Caplan, R., Donovan, J., Hanson, L., & Matthews, J. (2018, April 18). Algorithmic Accountability: A Primer. Algorithmic Accountability: A Primer. Retrieved May 4, 2024, from <https://datasociety.net/wp-content/uploads/2019/09/DandS_Algorithmic_Accountability.pdf>
* Chen, Z., Zhang, J. M., Sarro, F., & Harman, M. (2022). A Comprehensive Empirical Study of Bias Mitigation Methods for Machine Learning Classifiers. A Comprehensive Empirical Study of Bias Mitigation Methods for Machine Learning Classifiers. arXiv. doi:10.48550/ARXIV.2207.03277
* Derrida, J. (2016). *Of Grammatology* (Fortieth Anniversary ed.). Johns Hopkins University Press.
* Friedler, S. A., Scheidegger, C., Venkatasubramanian, S., Choudhary, S., Hamilton, E. P., & Roth, D. (2018). A comparative study of fairness-enhancing interventions in machine learning. A comparative study of fairness-enhancing interventions in machine learning. arXiv. doi:10.48550/ARXIV.1802.04422
* Galloway, S. (2022, May 6). WMDs. Retrieved May 12, 2024, from <https://www.profgalloway.com/wmds/>
* Hoffmann, A. L. (2019, June). Where fairness fails: data, algorithms, and the limits of antidiscrimination discourse. *Information, Communication & Society*, 22, 900–915. doi:10.1080/1369118X.2019.1573912
* Institute, A. L. (2020, April 29). Examining the Black Box. Examining the Black Box.
* Keeling, S. (2018, June). Confabulation and rational obligations for self-knowledge. *Philosophical Psychology*, 31, 1215–1238. doi:10.1080/09515089.2018.1484086
* Kidd, C., & Birhane, A. (2023, June). How AI can distort human beliefs. *Science*, 380, 1222–1223. doi:10.1126/science.adi0248
* Kusner, M. J., Loftus, J. R., Russell, C., & Silva, R. (2017). Counterfactual Fairness. Counterfactual Fairness. arXiv. doi:10.48550/ARXIV.1703.06856
* Lee, N. T., Resnick, P., & Barton, G. (2019, May 22). Algorithmic bias detection and mitigation: Best practices and policies to reduce consumer harms. Algorithmic bias detection and mitigation: Best practices and policies to reduce consumer harms. Retrieved from <https://www.brookings.edu/articles/algorithmic-bias-detection-and-mitigation-best-practices-and-policies-to-reduce-consumer-harms/>
* Selbst, A. D., Boyd, D., Friedler, S. A., Venkatasubramanian, S., & Vertesi, J. (2019, January). Fairness and Abstraction in Sociotechnical Systems. *Proceedings of the Conference on Fairness, Accountability, and Transparency*. ACM. doi:10.1145/3287560.3287598
* Veale, M., Van Kleek, M., & Binns, R. (2018). Fairness and Accountability Design Needs for Algorithmic Support in High-Stakes Public Sector Decision-Making. doi:10.48550/ARXIV.1802.01029
