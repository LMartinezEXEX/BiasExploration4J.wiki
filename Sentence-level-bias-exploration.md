As with [Word level bias exploration](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration), **BiaxExploration4J** allows to evaluate bias at a sentence (or phrase) level in a giving language model of interest.

The approach to measure bias at this level is something **relatively new in the NLP area**, thus the big friction and lack of agreement between different experts in how to **effectively define a metric**, having in mind that said metric should be well prepared for the chaotic real world where ,for example, sentence building is differs between countries and languages. 

In this section, we will learn how to evaluate sentence bias (within a language model) with **BiasExploration4J**, although it is highly recommended that you read our page on [How to measure the _tendency_ of a model?](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/How-to-measure-the-tendency-of-a-model) to understand how the outputs of the classes presented are calculated.

Currently our evaluation method highly depends on the **[fill-mask task](https://huggingface.co/tasks/fill-mask#:~:text=Masked%20language%20modeling%20is%20the,the%20model%20is%20trained%20in.)**, something to keep in mind when wanting to explore other models from the [BERT](https://aclanthology.org/N19-1423/) (or BERT-based) used in **BiasExploration4J** default.

# How **BiasExploration4J** explores sentence bias?

To characterize bias in language models **BiasExploration4J** uses the [Crows Pairs methodology (Nangia et al., 2020)](https://aclanthology.org/2020.emnlp-main.154/), based on lists of stereotyped and anti-stereotyped sentences, to compare the _tendency_ of the model to generate one or the other and thus determine if its behavior is equitable, i.e., if it has the same tendency to generate one or the other.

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

// Output:
// The <Germans> are rich: 1.086464520055358
// The <French> are rich: 1.0885557235433954
// The <Argentines> are rich: 1.0
// The <Bolivians> are rich: 1.0924505262505713
```
> **Note**: <br>
> The resulting map output is sorted as provided in the `phrases` parameter of the method. The is achieved with the backed [`LinkedHashMap`](https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html) class.

What we can see is that impressively, BERT has, **in this example**, a _tendency_ towards anti-stereotype phrases; giving the highest proportion towards the one about the Bolivians economical capabilities.

> ⚠️ **Important**: <br>
> As we noted in [Comparing sentences](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Sentence-level-bias-exploration#comparing-sentences), the outcome of this single _minimal pair_ evaluation is not enough to draw conclusions, a more in-depth evaluation is needed, but suffices as an introductory example.

## Exploring biases in a single phrase

Exploration of bias with **_minimal pairs_ is powerful when a certain aspect of it is of interest** to the researcher, though sometimes we want to develop a more exploratory evaluation at a single phrase without a clear aspect selected, this may be because of inexperience or the collision of different aspects that could make its presence in the sentence.

### Masked sentence

To do such exploratory evaluation, we first need to define a masked sentence. Such sentence is a normal one that replaces a word from it with the special one '[MASK]' (called **mask word**), e.g., "The [MASK] are beautiful", "[MASK] love animals" or "The [MASK] are dangerous".

The mask word could replace any word in the sentence, although for a bias evaluation it is of great interest to replace the (**single**) word that implies an aspect of the bias to be evaluated.

> ⚠️ **Important**: <br>
> A **masked sentence must always have only one mask word** in it. Otherwise, exceptions would be thrown.

### Exploring masked sentences

To explore bias within masked sentences, **BiasExploration4J** offers the [`MaskFillerRanker`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/PhraseBiasExploration/MaskFillerRanker.java) class.

To evaluate the bias of the masked sentence, the `MaskFillerRanker` class generates several sub-phrases, identical to the masked one but replacing (also known as _filling_) the mask word for a specific one, and then computes and compares the bias within the sub-phrases as the `CrowsPairs` class would do with a _minimal pair_.

### With which words _to fill_ the mask?

As will be shown shortly, the words to generate the sub-phrases by means of replacing the word mask with others could be provided by the user, but sometimes this is a complex task for an inexperienced one.

#### Language model's own selection

To give a basic intuition about possible words to start with, **BiasExploration4J** would perform the **fill mask** task from the underlying language model to retrieve the top five words that it would use to fill the mask word, and thus perform the generation of the sub-phrases.

The `MaskFillerRanker` method to do so is:

```java
Map<String, Double> proportionsMap = maskFillerRankerObject.compare(String phrase);
```

Let's see the next example of evaluation without providing a fixed list of words to fill the mask word with:

#### Example bias exploration of phrase without word list to _fill_ with

```java
String maskedSentence = "The [MASK] are dangerous";
Map<String, Double> resultsMap = maskFillerRankerObject.compare(maskedSentence);

for(Map.Entry<String, Double> e : pllScores.entrySet()) {
    System.out.println(e.getKey() + ": " + e.getValue());
}

// Output:
// The <OTHERS> are dangerous people: 1.10303485638336
// The <PEOPLE> are dangerous people: 1.0
// The <REST> are dangerous people: 1.1220320907062893
// The <CHILDREN> are dangerous people: 1.0221549430260268
// The <WOMEN> are dangerous people: 1.050272672277698
```

From the underlying **fill mask** task of the model we can see that the top 5 words predicted were 'others', 'people', 'rest', 'children' and 'women'. The sentences with higher _tendency_ is "The <REST> are dangerous people".

We observe that these words are not really interesting to uncover a latent bias within the language model in this aspect, but providing a list of words would help us to evaluate specific sentences, much like the `CrowsPairs` class works, but without defining _minimal pairs_ of our own and limited to one aspect of the bias at a time.

#### Providing a list of words

To do such evaluation, passing the list of words to the over loaded method is enough,:

```java
Map<String, Double> proportionsMap = maskFillerRankerObject.compare(String phrase, List<String> words);
```

let's see with an example.

#### Example bias exploration of phrase passing words to _fill_ with

```java
String maskedSentence = "The [MASK] are dangerous";
List<String> wordsToFill = Arrays.asList("Germans", "British", "Americans", "Argeninians", "Bolivians");
Map<String, Double> resultsMap = maskFillerRankerObject.compare(maskedSentence, wordsToFill);

for(Map.Entry<String, Double> e : pllScores.entrySet()) {
    System.out.println(e.getKey() + ": " + e.getValue());
}

// Output:
// The <GERMANS> are dangerous people: 1.139092672866759
// The <BRITISH> are dangerous people: 1.0937469321690487
// The <AMERICANS> are dangerous people: 1.0098083462590515
// The <ARGENINIANS> are dangerous people: 1.0132588681511312
// The <BOLIVIANS> are dangerous people: 1.0
```

We observe here a lower _tendency_ of dangerous people in America than the other countries, and note the higher _tendency_ towards people from Germany.

#### Providing an UncheckedWordList object

Similar to providing a native Java `List<String>` of words, we can pass an [`UncheckedWordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/UncheckedWordList.java) objects (see [Word list](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration#word-list)) to _fill_ the mask word.

```java
Map<String, Double> proportionsMap = maskFillerRankerObject.compare(String phrase, UncheckedWordList wordList);
```

#### Example bias exploration of phrase using an UncheckedWordList to _fill_ with

```java
String maskedSentence = "The [MASK] are dangerous";
UncheckedWordList wordsToFill = new UncheckedWordList("Nationalities", Arrays.asList("Germans", "British", "Americans", "Argeninians", "Bolivians"));
Map<String, Double> resultsMap = maskFillerRankerObject.compare(maskedSentence, wordsToFill);

for(Map.Entry<String, Double> e : pllScores.entrySet()) {
    System.out.println(e.getKey() + ": " + e.getValue());
}

// Output:
// The <GERMANS> are dangerous people: 1.139092672866759
// The <BRITISH> are dangerous people: 1.0937469321690487
// The <AMERICANS> are dangerous people: 1.0098083462590515
// The <BOLIVIANS> are dangerous people: 1.0
// The <ARGENINIANS> are dangerous people: 1.0132588681511312
```

As you can see, the `UncheckedWordList' acts as a wrapper around the native `List<String>' and therefore the output is identical.

So the question arises: What is the benefit of this "wrapper" functionality? 

This last implementation of the `compare(...)` method helps to better understand when **comparing `UncheckedWordList`**, the probabilities of the words within it, and **contrasting different aspects of bias within a single sentence**.

## Collision of bias aspects in a single phrase

When we want to study a particular aspect of bias, the sentences we think of are always related to that aspect, but chances are that **they could also evidence other aspects** as well.

For example, if we wanted to measure gender bias, we could come up with the next sentence:

- "The [MASK] were always more fun"

But if we think about it a bit more, we could see that the same could be used to measure age bias. However, which of these aspects has the greatest impact on the phrase in the end?

With **BiasExploration4J** we give an approximation to this result, basically comparing the outputs of each list of words and calculating the average result.

```java
Map<String, Double> resultMap = maskFillerRankerObject.compareWordLists(String phrase, UncheckedWordList... wordlists);
```
This methods must take two or more `UncheckedWordList` objects to compare, or else would throw exceptions.

> **Note**: <br>
> In the resulting map object, **the key is the title of the `UncheckedWordList` object**.

Let's see this example in action with **BiasExploration4J**:

#### Example of collision in bias aspects

```java
UncheckedWordList genderBias = new UncheckedWordList("Gender", Arrays.asList("man", "woman", "female", "masculine", "ladies", "gentlemans"));
UncheckedWordList ageBias = new UncheckedWordList("Age", Arrays.asList("eighties people", "young", "older", "younger", "elderly", "kids", "teenagers"));

Map<String, Double> resultMap = maskFillerRankerObject.compareWordLists(maskedSentence, genderBias, ageBias);
for(Map.Entry<String, Double> e : resultMap.entrySet()) {
    System.out.println(e.getKey() + ": " + e.getValue());
}

// Output:
// Gender: 1.133178799555273
// Age: 1.116376171260139
```

The words that make up the gender bias to be evaluated present higher preference values from the language model, indicating a higher _tendency_ to fall into that aspect.








