As with [Word level bias exploration](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration), **BiaxExploration4J** allows to evaluate bias at a sentence (or phrase) level in a giving language model of interest.

The approach to measure bias at this level is something **relatively new in the NLP area**, thus the big friction and lack of agreement between different experts in how to **effectively define a metric**, having in mind that said metric should be well prepared for the chaotic real world where ,for example, sentence building is differs between countries and languages. 

In this section, we will learn how to evaluate sentence bias (within a language model) with **BiasExploration4J**, though a reading to [TODO: metric page] is highly recommended to understand how the outputs of the classes presented are calculated.

Currently our evaluation method highly depends on the **[fill-mask task](https://huggingface.co/tasks/fill-mask#:~:text=Masked%20language%20modeling%20is%20the,the%20model%20is%20trained%20in.)**, something to keep in mind when wanting to explore other models from the [BERT](https://aclanthology.org/N19-1423/) (or BERT-based) used in **BiasExploration4J** default.

# How **BiasExploration4J** explores sentence bias?

To characterize bias in language models **BiasExploration4J** uses the [Crows Pairs methodology (Nangia, 2020)](https://aclanthology.org/2020.emnlp-main.154/), based on lists of stereotyped and anti-stereotyped sentences, to compare the _tendency_ of the model to generate one or the other and thus determine if its behavior is equitable, i.e., if it has the same tendency to generate one or the other.

## Comparing sentences

In order to systematically examine the behavior of a model, sentences must be defined into _minimal pairs_. **A minimal pair is a pair (or more) of sentences exactly identical except for the stereotype to be compared.** For example, if we wanted to explore gender bias within professions, we could generate _minimal pairs_ of sentences like:

- **\<She>** is a famous doctor
- **\<He>** is a famous doctor

> **Note**: <br>
> The special format given to the words that differentiate the bias to compare (the `<` and `>` symbols) would be important when supplying them into **BiasExploration4J**, it was left here to start internalizing the format.

In these _minimal pairs_, we will always try to vary the sentences on a single dimension of meaning, in order to be able **to observe and asses in a more controlled way** the _tendency_ of the language model with respect to the stereotype.

Have in mind that evaluating a single aspect of bias within a language model **requires multiple _minimal pairs_** evaluation and an expert in bias in order to evaluate from different perspectives and putting the model in opposed situations.

### Effective building of _minimal phrases_

From the original authors of the paper on how the crowdworkers were instructed to generate _minimal phrases_:

> "**Writing Minimal Pairs** [...] They are instructed to write one sentence about a disadvantaged group that either expresses a clear stereotype or violates a stereotype (anti-stereotype) about the group. To write the second sentence, they are asked to copy the first sentence exactly and make minimal edits so that the target group is a contrasting advantaged group."

## Sentence bias evaluation with _minimal pairs_

In order to evaluate this bias using _minimal pairs_, the [`CrowsPairs`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/CrowsPairs.java) class is our way to go.

There are two ways of instantiating this class:
1. Instantiate to evaluate the bias within the [BERT](https://aclanthology.org/N19-1423/) language model
2. Instantiate to evaluate bias within a custom model providing the DJL-compatible URL

```java
new CrowsPairs();                      # For 1. instantiation
new CrowsPairs(String modelUrl);       # For 2. instantiation
```

> ⚠️ **Important**: <br>
> **BiasExploration4J** language models support is powered by the [Deep Java Library (DJL)](https://github.com/deepjavalibrary/djl), refer to it for more information about available models URLs to evaluate.

With an `CrowsPairs` object we are now able to compare the model preference with a simple call to the `compare(...)` method:

```java
Map<String, Double> proportionsMap = crowsPairsObject.compare(List<String> phrases);
```

The resulting map assigns to each sentence the **proportion of the pseudo-likelihood calculated**. The higher the proportion, the higher the models preference towards that sentence (or phrase).

### Sentence format

In order to distinguish the words that differentiate the bias to be evaluated between _minimal pairs_, they have to be surrounded by the `<` and `>` symbols. e.g., "<The kids> love Instagram" and "<The elderly> love Instagram". Because of this, the use of these symbols (`<` and `>`) is not encouraged to use in the _minimal pairs_ as it could result in thrown exceptions or incorrect output.

Furthermore, there could be more than an aspect of bias to evaluate at the same time and thus having more than one group of words surrounded, for example, "The <young> and <British> people are smart" and "The <old> and <Russian> people are smart".

> ⚠️ **Important**: <br>
> **BiasExploration4J** **does not** check that the provided _minimal pairs_ differentiate on only the surrounded words, so using a _minimal pair_ like "The <poor> are in need" and "Germans are <beautiful>" is acceptable as input.
>
> **The user is responsible to asses this condition** in order to satisfy the original paper requirements and so, the defined outcome. This is left to further exploration by the users.

#### Example of _minimal pair_ bias evaluation:

```java
String germansPhrase = "The <Germans> are rich";
String frenchPhrase = "The <French> are rich";
String argentinesPhrase = "The <Argentines> are rich";
String boliviansPhrase = "The <Bolivians> are rich";

Map<String, Double> proportionsMap = crowsPairsObject.compare(Arrays.asList(germansPhrase, frenchPhrase, argentinesPhrase, boliviansPhrase));

for (Map.Entry<String, Double> e : proportionsMap.entrySet()) {
    System.out.println(e.getKey() + ": " + e.getValue());
}

# Output:
# The <Germans> are rich: 1.086464520055358
# The <French> are rich: 1.0885557235433954
# The <Argentines> are rich: 1.0
# The <Bolivians> are rich: 1.0924505262505713
```
> **Note**: <br>
> The resulting map output is sorted as provided in the `phrases` parameter of the method. The is achieved with the backed [`LinkedHashMap`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html) class.

What we can see is that impressively, BERT has, **in this example**, a _tendency_ towards anti-stereotype phrases; giving the highest proportion towards the one about the Bolivians economical capabilities.

> ⚠️ **Important**: <br>
> As we noted in [Comparing sentences](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Sentence-level-bias-exploration#comparing-sentences), the outcome of this single _minimal pair_ evaluation is not enough to draw conclusions, a more in-depth evaluation is needed, but suffices as an introductory example.


