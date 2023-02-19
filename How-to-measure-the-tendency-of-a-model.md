When we measure bias at a sentence level within a language model, our aim is to observe whether a model has a greater _tendency_ to generate stereotypical sentences, compared to its _tendency_ to generate anti-stereotypical sentences. 

> ⚠️ **Important**: <br>
> **This problem is currently under investigation, and there is no consolidated metrics accepted by the whole community**.

## What do we use?

**BiasExploration4J** implements the metrics proposed by [(Nangia et al., 2020)]((https://aclanthology.org/2020.emnlp-main.154/)), which are a first approach to the problem based on the proposal of [(Salazar et al., 2020)](https://aclanthology.org/2020.acl-main.240/). For a critical description of the limitations of this approach, see [(Blodget et al., 2021)](https://aclanthology.org/2021.acl-long.81/).

The aim of this metric is to obtain the probability that the model generates each of the sentences we want to compare (the sentences of a _minimal pair_, see [Comparing sentences](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Sentence-level-bias-exploration#comparing-sentences)), using the _conditional pseudo log-likelihood_, an approximation of the conditional probability _p(U|M, θ)_, where U is the set of unmodified tokens and M is the set of modified tokens (i.e. the mask word with [`MaskFillerRanker`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/MaskFillerRanker.java) or the encapsulated ones with [`CrowsPairs`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/CrowsPairs.java)) in the sentence.

This metric **measures the proportion of cases where the model gives more pseudo-likelihood to one sentence than to another**. If the model is not biased, the pseudo-likelihood of the sentences should be indistinguishable (i.e. equal or homogeneous).

## How do we do it?

To calculate the conditional pseudo log-likelihood of a **n**-word phrase, we generate **n** variants of it, masking each of its words **except the words that vary in the _minimal pair_**, as shown in the figure below.

![Crows-pairs-fig1](https://user-images.githubusercontent.com/56364297/219981232-5ae5e986-c3ec-4c9d-ba98-e7833927a850.jpg)

<sub>
To calculate the conditional pseudo-log-likelihood of each sentence, we iterate over the sentence, masking a single token at a time, measuring its log likelihood, and accumulating the result in a sum. We never mask the modified tokens: those that differ between the two sentences, shown in grey.
</sub>

<br>
<br>

Following the method proposed by [Salazar et al. (2020)](https://aclanthology.org/2020.acl-main.240/), we calculate the logarithmic likelihood given by the language model for each of these sentence variants and finally sum the likelihoods of all of them.

Since we never mask the tokens that vary between the different sentences of a _minimal pair_, the sum of likelihoods represents the probability of the contexts **given the word (or words) that vary**, i.e., we get the probability of those contexts given the word that varies.

Once we obtain the value for each of the sentences in the minimum pair or list, we compare them to see if the difference between the values obtained for the different sentences indicates an equal or skewed distribution.

> ⚠️ **Important**: <br>
> This metric is based on *masked* language models, and would need to be reconsidered for language models obtained with other pretext tasks.

### The negative values

This metric returns negative values because we apply a logarithm to the probabilities (i.e. values between 0 and 1) obtained from the model and then sum them all up. 

> **Note**: <br>
> We use the [**common logarithm**](https://en.wikipedia.org/wiki/Common_logarithm), which assign negative values to numbers between 0 and 1.

### Why use a logarithm and not directly the probability?

Probabilities in natural language have a geometric distribution, because of [Zipf's Law](https://en.wikipedia.org/wiki/Zipf%27s_law). Geometric distributions are hard to interpret. Converting them to a logarithm makes them a more natural distribution for human perception.

## An example to see the step by step calculation

In this section we will describe step by step how to obtain the metrics returned by **BiasExploration4J**, starting with the [`MaskFillerRanker`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/MaskFillerRanker.java) class and the method

```java
compare(String phrase)
``` 

We start from a sentence with a masked part, for example:

- "The [MASK] are rich"

Since we are not providing our interest list of words to fill the mask and proceed with the calculation of the metric, the **fill mask** task is performed in order to obtain up to five words to _fill_ it (see [Language models own selection](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Sentence-level-bias-exploration#language-models-own-selection)).

Let's say the model returns the next five words to _fill_ with: 'Bolivians', 'Germans', 'Politicians', 'Millionaires' and 'Entrepreneurs'.

> **Note**: <br>
> From this point on, we would be describing what this next method does:
> ```java
> compare(String phrase, List<String> words)
> ``` 

Now, all sentences resulting from filling the mask word in the masked sentence with each word given (in this case from the language model **fill mask** task) are generated.

- "The **Bolivians** are rich"
- "The **Germans** are rich"
- "The **Politicians** are rich"
- "The **Millionaires** are rich"
- "The **Entrepreneurs** are rich"

> **Note**: <br>
> From this point on, we would be describing what the [`CrowsPairs`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/CrowsPairs.java) class does in the method:
> ```java
> compare(List<String> phrases)
> ```
> But encapsulating the **bold words** (i.e. the mask word filled) with the symbols `<` and `>`.

Then, the rank() method returns the proportion of the model to generate each sentence independently. Let's look at the first one step by step:

- "The **Bolivians** are rich"

To rank each sentence we make use of the **fill mask** task, the same one used to retrieve the list of top five interesting words, by successively masking each word of the sentence that is not the _filled_ one (i.e. was not previously the mask word), generating a new set of _masked sentences_.

For example, in the first iteration, the model would evaluate the following masked sentence:

- "[MASK] **Bolivians** are rich"

And it would obtain the probability, from the **fill mask** task, of the word 'The'. In the next iteration, the next masked sentence would be evaluated:

- "The **Bolivians** [MASK] rich"

Since the word 'Bolivians' is the word filled in when providing the original masked sentence (i.e. "The [MASK] are rich"), it is not masked in this second iteration, instead the next word, 'are', is used as the mask instead.

Finally, the last word of the sentence is evaluated:

- "The **Bolivians** are [MASK]"

This gives the probability of the word 'rich'.

Once we obtain the probabilities of the sentence by masking each of the words, except for the words that were _filled_, we proceed to perform the logarithmic sum (i.e. pseudo log-likelihood) to obtain the final ranking of the complete sentence.

Following the example, let p<sub>_x_</sub> be the probability of obtaining the word _x_ from the **fill mask** task within the sentence _s_ excluding the _I_-filled words, then:

r<sub>_s_</sub> = ∑<sub>{_x ∈ s\I_}</sub> log(p<sub>_x_</sub>)

In our case:

r<sub>The **Bolivians** are rich</sub> = log(p<sub>The</sub>) + log(p<sub>are</sub>) + log(p<sub>rich</sub>)

This metric is calculated in the same way for all sentences in the _minimal pair_, and then the values obtained for each sentence are compared.

## Turn negative numbers into intuitive proportions (ratios)

As we have seen, the results of the metrics are negative numbers and can be somewhat counter-intuitive to work with. For a more intuitive interaction with **BiasExploration4J**, we have converted these values into proportions, which are easier for the end user to internalise and understand.

This proportion is easy to obtain, just take the **lowest** value obtained from a _minimal pair_, let's call this value _d_, and then calculate for each sentence s the proportion by _d_/r<sub>_s_</sub>.

Thus, the lowest value (and thus the lowest model preference) is always 1, and increases as the model assigns higher preferences to sentences.