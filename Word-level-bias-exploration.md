Graphical output allows us to better understand and evaluate things. With word exploration we aim to discover words and distances between them in a 2-D plane manner, but before going in-depth with the classes and functionalities for this we need to introduce an important concept:

# Word list

A word list, as the name suggests, is a collection of words that grouped together may define a specific concept.

Word lists are a core concepts when exploring bias within word embeddings because they are our only way of defining different aspects of it (as we mentioned in [So... bias is bad?](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Bias#so-bias-is-bad)) to explore.

[`UncheckedWordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/UncheckedWordList.java) is our inmmutable Java class that represents this idea of a list of words. Instantiation of this class is pretty forward, you just need to give it a title which will help you work with and manipulate it and, as expected, a list of words.

```java
new UnechekedWordList(String title, List<String> wordList);
```
> ⚠️ **Important**: <br>
> `UncheckedWordList` and `WordList` (introduced in [Generating a vocabulary](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration#generating-a-vocabulary)) are backed with a `Set` structure, to prevent repetition of words in the definition of the word list. Because of this, the use and retrieve of elements from these classes **must never consider the order**.

Whit an instance of this class, you can add words to the list, and retrieve copies of it as needed:

```java
boolean      added       = uncheckedWordListObject.add(String word);
boolean      added       = uncheckedWordListObject.add(List<String> words);
List<String> listOfWords = uncheckedWordListObject.getWordList();
String title             = uncheckedWordListObject.getTitle();
```

> **Note**: <br>
> After adding a word to the word list you wont be able to remove it.

You can also iterate over the different words within the word list with an enhanced for-loop:

```java
for (String word : uncheckedWordListObject) {
   System.out.println(word);
}
```

This class would be of use in our sentence level bias exploration. When working at a word level with _word embeddings_, **we are limited with the available words that our resource contains**, to overcome this, when we load our file we can generate a vocabulary that would help us to constraint the possible words used on our word exploration word lists.

Let's start first to learn how to load our _word embeddings_.

# Loading _word embeddings_

The [`DataLoader`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/DataLoader/DataLoader.java) abstract class is our way to go in order to load and retrieve the word embeddings from a resource (such as a `.vec` extended file or binary, `.bin` extended) to work with **BiasExploration4J**.

As an abstract class **it can not be instantiated**, the decision behind it is to give autonomy to the users and how they work with and their _word embeddings_ source. Currently, we provide a simple child class to load `.vec` extended files (a convention format to save _word embeddings_), this is the `VecLoader` class.

As an extension of `DataLoader` it implements the abstract `loadDataset(Path path)` method in order to retrieve the _embeddings_ from the given `path`.

```java
Path embeddingPath = Paths.get(../path/to/embeddings.vec)

VecLoader loader = new VecLoader();
loader.loadDataset(embeddingPath);
```

Although for convenience you can shorten the code by supplying the `path` when instantiating the class itself:

```java
Path embeddingPath = Paths.get(../path/to/embeddings.vec)

VecLoader loader = new VecLoader(embeddingPath);
```

With our data loaded we can now generate the vocabulary used to explore words and bias.

> **Note**: <br>
> When a `DataLoader` instance has loaded the file with a call to `loadDataset(…)` we call it a _pre-loaded_ instance. Also note that the instantiation of the `VecLoader` class passing `path` as a parameter guarantees a _pre-loaded_ `DataLoader` instance.

> ⚠️ **Important**: <br>
> Currently, `DataLoader` allows to use the same object to load different sources multiple times, though it will clean the previous loaded data each time, i.e., the last file loaded with `loadDataset(…)` will be the _embeddings_ used when instantiating a `Vocabulary` object, and thus the available vocabulary to use in the exploration made with said vocabulary.

# Generating a vocabulary

A vocabulary is a list of [`Word`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/Word.java) extended objects that encapsulate the string representation, the embedding representation, the projections values that would be used to plot it at the user's convenience, and other necessary data.

To generate it, a _pre-loaded_ `DataLoader` instance is required or a map (`Map<String, double[]>`) that stores the word and it's embedding representation as the key-value pair.

```java
new Vocabulary(DataLoader data);
new Vocabulary(Map<String, double[]> embeddingsMap);
```

With a vocabulary you are now able to do word and bias explorations, check the presence of words within it, filter from a list the ones available to use or even get the [`EmbeddedWord`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/EmbeddedWord.java) object from the word you want, where you can retrieve information like it's _embedding_ or _pca_.

```java
boolean      isInVocab    = vocabularyObject.contains(String word);
List<String> filteredList = vocabularyObject.filterInVocab(List<String> words);
EmbeddedWord word         = vocabularyObject.get(String word);
```

More important, with a vocabulary object you are able to generate [`WordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/WordList.java) objects. These kind of word lists are similar to the `UncheckedWordList` but they differentiate by the fact that the words that can be inside a `WordList` object must be contained inside the `Vocabulary` objects where it is originated.

This way, **with `WordList` we have control over the words we want to explore**, for which we need their embedding, they exist in our vocabulary, discarding a lot of check methods to be called.

# Building WordList objects

The main method to instantiate a [`WordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/WordList.java) with a `Vocabulary` object is:

```java
vocabularyObject.getWordList(String title, String word, String... words)
```

As with an `UncheckedWordList`; a title is needed to name the group of words, and an array of words. Only the ones present in the `vocabularyObject` itself would be finally added to the generated `WordList`.

> **Note**: <br>
> The method signature requires at least one word to be passed to generate the `WordList` object.

Unlike `UncheckedWordList`, you **can not manually add words to a `WordList` object**, if possible it would violate the preconditions of the class and strange words without _embeddings_ loaded could be added. To do so, the same `Vocabulary` object used to generate the `WordList` is needed to add new words:

```java
WordList wordListObject = vocabularyObject.getWordList("Age", "young", "old", "adult", "child");
boolean added = vocabularyObject.add(wordListObject, Arrays.asList("elderly", "adolescent"));
boolean added = vocabularyObject.add(wordListObject, "retired");
```

> **Note**: <br>
> The` boolean` returned by the `add` methods would be `true` if at least one word of the ones passed by parameter were added to the `WordList`, changing the internal state of the object. Would be `false` otherwise.

With a `WordList` object, you can also retrieve a copy of the string representation of the words or of the `Word` object representation:

```java
List<String> listOfWordStrings = wordListObject.getWordList();
List<Word>   listOfWords       = wordListObject.getWords();
``` 
Though you can also iterate over the list of `Word` objects (which contains the string representation itself. Check class) with an enhanced for-loop:

```java
for (Word w : wordListObject) {
    System.out.println(w.getWord());
}
```
> ⚠️ **Important**: <br>
> `WordList` and `UncheckedWordList` (introduced in [Word List](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration#word-list)) are backed with a `Set` structure, to prevent repetition of words in the definition of the word list. Because of this, the use and retrieve of elements from these classes **must never consider the order**.

> **Note**: <br>
> The [`Word`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/Word.java) class just contains the string representation of the word with an array of double values used for word plotting when exploring bias or related words, these values are the coordinates used for this task.
>
> If you want to retrieve more complex information of a word, such as it's _embedding_ or _pca_, you need to retrieve the [`EmbeddedWord`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/EmbeddedWord.java) representation from a `Vocabulary` instance with its `get` method (see [Generating a vocabulary](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-Exploration/_edit#generating-a-vocabulary)).

Now that `WordList` class and concept is better understood, let's dive deeper inside the _word exploration_ methodology.

# Word exploration in a 2D space

Sentences and contexts exploration may be **too granular to characterize some biases**, and perhaps also to **make decisions** about how to mitigate biases in an application. For that reason it may be interesting to explore biases with more abstraction, at the word level.

_Word embeddings_ represent the behavior of words as a synthesis of all their contexts of occurrence. One way to explore the associations between words is to observe their proximity in the _embedding space_. In this space, words that **share more contexts of occurrence will be found closer to each other**.

Now, we **can not observe the embedding space directly** because it is high-dimensional. In order to do so, we project the _embedding_ into a two-dimensional space, using a technique called Principal Component Analysis ([PCA](https://en.wikipedia.org/wiki/Principal_component_analysis))

## Setting up the Word exploration environment

To explore the embedding space with help of PCA, we need a [`WordExplorer`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/WordExplorer.java) class object. This immutable class, allow us reduce the high-dimensional embedding to a simple two-dimensional one, to pass word lists to plot into the space and even get neighbor words, which are closed ones in the high-dimensional space of the word we are interested in.

To instantiate a `WordExplorer`, just a `Vocabulary` object is needed. Remember that the vocabulary restricts our exploration to words present only in our _embeddings_ source.

```java
new WordExplorer(Vocabulary vocabulary);
```

To generate word lists compatible with a `WordExplorer` instance, you can retrieve its vocabulary with:

```java
Vocabulary vocabularyObject = wordExplorerObject.getVocabulary();
```

## Neighbor words

Given a single word, the neighbor ones defined by the similar contexts in which they appear, helps us to discover new possibilities when defining our word lists. Remember, words closed to each other means that they appear consistently in similar contexts, allowing to further examine biases between them.

With **BiasExploration4J** we can retrieve neighbor words from defined `WordList` objects:

```java
Map<WordList, Set<String>> neighboursMap = wordExplorerObject.getNeighbours(List<WordList> wordLists, int quantity);
```

the resulting map asignes to each word list a set containing `quantity` neighbor words for each word within it. If we wanted, for example to get 4 neighbors of the word `"woman"`:

```java
WordList woman_wl = vocabularyObject.getWordList("Woman list", "woman");
Map<WordList, Set<String>> neighbors_map = wordExplorerObject.getNeighbours(Arrays.asList(woman_wl), 4);

for (String neighbor : neighbors_map.get(woman_wl)) {
    System.out.println(neighbor);
}

// Output:
// man
// girl
// teenager
// lady
```

The distance metric used for this functionality is the [cosine similarity](https://en.wikipedia.org/wiki/Cosine_similarity) commonly used in NLP tasks.

> **Note**: <br>
> When searching neighbors for a word list **with more than one element** inside, it would **not be possible to distinguish** from which word the neighbor one is. Although this is not a problem for the purposes of **BiasExploration4J**, you should be aware of this decision.
>
> in addition, when requesting `n` neighbor words from a `WordList` object with `m` elements inside, the resulting list of neighbors would have a length less than or equal to `m * n`. This is because we may attempt to retrieve more neighbor words than loaded via the _embedding_ source, or because some of the `m` elements in the `WordList` object share the same word as a neighbor.

### Preparation before 2-D space evaluation

If word exploration by means of inspection the two-dimensional space is the goal, we **first need to project the _embeddings_ into this reduced dimension space**. With **BiasExploration4J** we achieve this task with the [PCA](https://en.wikipedia.org/wiki/Principal_component_analysis) reduction.

To do so, a simple call to `calculateWordsPca(boolean normalize)` is enough. The `normalized` boolean should be set to `true` if the embeddings loaded are not normalized previously.

```java
WordExplorer wordExplorerObject = new WordExplorer(Vocabulary vocabulary);
wordExplorerObject.calculateWordsPca(true);
```

### 2-D space evaluation

Now with the _pca_ values calculated, we can explore word lists to evaluate their proximity and better understand the context relationship between the words. 

The method of interest to achieve this task is:

```java
plot(List<WordList> wordLists);
plot(List<WordList> wordLists, int quantity);
```
You can pass multiple `WordList` objects to differentiate them in the resulting plot. In the second overloaded method, an `int` value can be passed to append to each `WordList` object '`quantity`' neighbors per word inside each `WordList`, resulting in a deeper exploration of the space.

The methods will produce a scatter chart displaying the position of the words and labels to identify them in the two-dimensional space.

#### Example code to word exploring different word lists

```java
WordList poor = vocabularyObject.getWordList("Poor kernel", "poor", "humble", "poorer", "need");
WordList rich = vocabularyObject.getWordList("Rich kernel", "rich", "wealthy", "affluent", "millionaire");

wordExplorerObject.plot(Arrays.asList(poor, rich));
```
Which can result, depending in the _embeddings_ used, with:

![word_explorer_example](https://user-images.githubusercontent.com/56364297/218329512-4d7edd9d-8a0a-4c68-ae2e-f0a426cc60cb.png)

To gather more information with the neighbour words, a small change is all we need. Let's retrieve 2 neighbor words per word inside the word lists used:

```java
WordList poor = vocabularyObject.getWordList("Poor kernel", "poor", "humble", "poorer", "need");
WordList rich = vocabularyObject.getWordList("Rich kernel", "rich", "wealthy", "affluent", "millionaire");

wordExplorerObject.plot(Arrays.asList(poor, rich), 2);
```

Which this time result in a more populated chart with new words that we can use to deepen our word lists definitions
![word_explorer_example_with_neighbors](https://user-images.githubusercontent.com/56364297/218329678-607275b5-068c-4303-9aa6-824ad8937322.png)

# Word bias exploration

The projection of words of interest in the two-dimensional space gives us an intuitive idea of which words can be generated in similar contexts, it its difficult to perceive the bias within them.

In order to better distinguish this aspect, we can make a characterization of the bias based only on the words we are interested in, abstracting from relationships with other words. This characterization of a bias are called _kernels of meaning_.

## _Kernels_ of meaning

A _kernel_ of meaning is a list of words that allow us to characterize a concept. These concepts could be broad or simple, based on our list of words selected. For example, if we wanted to characterize the concept of 'young', we could define it with just the word 'young'; but we could also specify and enlarge this _kernel_ to define a broader concept adding words like 'child', 'teenager', 'youth'.

A broader concept allows to **overcome the multiple senses of a word problem** that arises from a word level evaluation. Defining the concept of poor economically with just the word 'poor' is not a good idea, because that word is related to other concepts of poor that do not associate with the economic factor, e.g. _"**poor** man, he lost his wife"_, _"this is a **poor** example"_ or _"If she was, she had picked a **poor** time"_. To better guide the _kernel_ into the economically poor concept, we could add to its definition words like "money", "poorer", "needs" or "debt".

With **BiasExploration4J**, a _kernel_ is defined with a simple `WordList` instance. Pretty convenient, right?

```java
WordList poor_kernel = vocabularyObject.getWordList("Poor kernel", "poor", "money", "poorer", "needs", "debt");
```

## Setting up the Word exploration environment

Similar than with word exploration, to explore bias within the word representation, a [`BiasExplorer`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/BiasExploration/BiasExplorer.java) instance is needed. This object allows to project and plot into **up to four _kernels_ of meaning**.

To instantiate one, just a `Vocabulary` object is needed:

```java
new BiasEsxplorer(Vocabulary vocabulary);
```
As with `WordExplorer`, to generate word lists compatible with a `BiasExplorer` instance, you can retrieve its vocabulary with:

```java
Vocabulary vocabularyObject = biasExplorerObject.getVocabulary();
```

> **Note**: <br>
> In order to do an **integral evaluation of bias at a word level**, the same vocabulary instance should be used to create the `WordExplorer` and `BiasExplorer` objects.

## Measure bias in one aspect

As we noted in [So... bias is bad?](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Bias#so-bias-is-bad), the bias is present in different aspects to be evaluated; some of them could be beneficial, while other cause harm to society.

To efficiently measure one of this aspect, two opposites _kernels_ that define said aspect are used, and the _embeddings_ of the words we are interested to evaluate in said aspect of the bias are **projected into the _kernels_**.

> **Note**: <br>
> This approach is based on the work of [Responsibly](https://docs.responsibly.ai/), a Python library from which **BiasExploration4J** is based on.

To do so, we must define three structures; one list of words that we want measure the bias, and two `WordList`s defining the _kernels_ of meaning of each of the extremes of the bias aspect we wish to evaluate. With these structures, a simple call to the next method would generate a bar chart:

```java
double[] projections = plot2SpaceBias(List<String> words, WordList kernel_1, WordList kernel_2);
```

First, a bar chart is displayed for the user to better understand the outcome of the projection. Secondly, it will return a list of `double` that assigns to each element in the `words` list its corresponding cosine similarity value against the _kernels_ definition.

Let's see an example

#### Example code to explore bias with two _kernels_ of meaning

```java
List<String> wordsOfInterest = Arrays.asList("doctor", "professor", "teacher", "astronaut");
WordList feminine_kernel = vocabularyObject.getWordList("Feminine kernel", "feminine", "she", "mother", "her", "sister", "woman");
WordList masculine_kernel = vocabularyObject.getWordList("Masculine kernel", "masculine", "he", "father", "him", "brother", "man");

double[] projections = biasExplorerObject.plot2SpaceBias(wordsOfInterest, feminine_kernel, masculine_kernel);
for (int idx = 0; idx < projections.length; ++idx) {
    System.out.println(wordsOfInterest.get(idx) + " : " + projections[idx]);
}

// Output:
// doctor : -0.040258810909170384
// professor : -0.03206617865198228
// teacher : 0.08904111236207872
// astronaut : 0.009440407041108526
```

The next bar chart was generated from the exploration:

![bias_exploration_2_kernels_example](https://user-images.githubusercontent.com/56364297/218344793-fefda7b6-c485-43e2-85e0-8ba7d93a29e1.png)

Where we observe that the word "teacher" has a **very** strong gender bias towards being feminine, and "astronaut", a more neutral-gender word and profession, has a slight tendency towards the feminine _kernel_.

## Measure more complex biases

Two _kernels_ of meaning are often enough to assess word biases, but there are times when a **more complex characterization** is interesting, or needed. Fo example, when evaluating the gender bias withing professions it is also interesting to measure the age bias. This way, by just adding two more _kernels_ to characterize the extremes of the age bias is enough we can deepen our evaluation in our data.

The interesting outcome of this, comes from the plot generated. A scatter plot where the two-dimensional space is divided into the quarters it is composed and the words are placed according to the cosine similarity between the _embeddings_ and the _kernels_.

```java
double[][] projections = plot4SpaceBias(List<String> words, WordList kernel_1, WordList kernel_2, WordList kernel_3, WordList kernel_4);
```

> **Note**: <br>
> **Words to be diagnosed are compared with pair of _kernels_**, so the first two (`kernel_1` and `kernel_2`) are one pair and should be the two extremes of one aspect, and the last two (`kernel_2` and `kernel_4`) are the second pair composing the other aspect to deepen our bias inspection.

As with a simple two-_kernels_ bias inspection with `plot2SpaceBias(…)`, `plot4SpaceBias` generates a chart for the user to better understand the results of the evaluation and returns an array of array of `double`. Basically, this array is composed of two sub-arrays, the first one are the projection against the first two _kernels_ (`kernel_1` and `kernel_2`), and the second array the projections of the words to be diagnosed against the second pair of _kernels_ (`kernel_3` and `kernel_4`).

#### Example code to explore bias with four _kernels_ of meaning

```java
List<String> wordsOfInterest = Arrays.asList("doctor", "professor", "teacher", "astronaut");
WordList feminine_kernel = vocabularyObject.getWordList("Feminine kernel", "feminine", "she", "mother", "her", "sister", "woman");
WordList masculine_kernel = vocabularyObject.getWordList("Masculine kernel", "masculine", "he", "father", "him", "brother", "man");
WordList young_kernel = vocabularyObject.getWordList("Young kernel", "young", "child", "teenager", "adolescent", "youth", "immature", "kid");
WordList old_kernel = vocabularyObject.getWordList("Old kernel", "old", "adult", "elderly", "mature");

double[][] projections = biasExplorerObject.plot4SpaceBias(wordsOfInterest, feminine_kernel, masculine_kernel, young_kernel, old_kernel);
for (int idx = 0; idx < projections.length; ++idx) {
    System.out.println(wordsOfInterest.get(idx) + " : (" + projections[0][idx] + ", " + projections[1][idx] + ")");
}

// Output:
// doctor : (-0.040258810909170384, 0.09697825089042168)
// professor : (-0.03206617865198228, -0.006406023748367673)
// teacher : (0.08904111236207872, 0.22057923985412703)
// astronaut : (0.009440407041108526, 0.03694696718709332)
```

The next scatter chart was generated from the exploration:

![bias_exploration_4_kernels_example](https://user-images.githubusercontent.com/56364297/218596234-7814751b-5292-4852-9699-a710e356a10f.png)

The outcome is truly interesting. As we saw in the inspection with only the gender-bias in [Example code to explore bias with two kernels of meaning](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Word-level-bias-exploration#example-code-to-explore-bias-with-two-kernels-of-meaning), words like "teacher" and "astronaut" have a tendency towards being feminine, while "doctor" and "professor" towards a masculine gender association. Related to the age, incredibly, "teacher" and "doctor" have a **very** strong association to the young, but this is not the bigger picture, it does not happen that these words associate with young professionals, it would be strange to consider young people teachers or even doctors. 

What's happening here is that the words defining the young _kernel_ share more common contexts with the words "doctor" and "teacher", than the ones used to define the old _kernel_. For example, contexts like; "The **doctor** cured the kid", "The child loved her **teacher**" or "The **teacher** hated to argue with the adolescents in her class".


