Graphical output allows us to better understand and evaluate things. With word exploration we aim to discover words and distances between them in a 2-D plane manner, but before going in-depth with the classes and functionalities for this we need to introduce an important concept:

# Word list

A word list, as the name suggests, is a collection of words that grouped together may define a specific concept.

Word lists are a core concepts when exploring bias within word embeddings because they are our only way of defining different aspects of it (as we mentioned in [So... bias is bad?](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Bias#so-bias-is-bad)) to explore.

[`UncheckedWordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/UncheckedWordList.java) is our inmmutable Java class that represents this idea of a list of words. Instantiation of this class is pretty forward, you just need to give it a title which will help you work and manipulate it and, as expected, a list of words.

```java
new UnechekedWordList(String title, List<String> wordList);
```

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
> When a `DataLoader` instance has loaded the file with a call to `loadDataset(...)` we call it a _pre-loaded_ instance. Also note that the instantiation of the `VecLoader` class passing `path` as a parameter guarantees a _pre-loaded_ `DataLoader` instance.

> ⚠️ **Important**: <br>
> Currently, `DataLoader` allows to use the same object to load different sources multiple times, though it will clean the previous loaded data each time, i.e., the last file loaded with `loadDataset(...)` will be the _embeddings_ used when instantiating a `Vocabulary` object, and thus the available vocabulary to use in the exploration made with said vocabulary.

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
WordList wordListObject = vocabularyObject.getWordList("Age", "young", new String[] { "old", "adult", "child" });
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

### Preparation before 2-D space evaluation

If word exploration by means of inspection the two-dimensional space is the goal, we **first need to project the _embeddings_ into this reduced dimension space**. With **BiasExploration4J** we achieve this task with the [PCA](https://en.wikipedia.org/wiki/Principal_component_analysis) reduction.

To do so, a simple call to `calculateWordsPca(boolean normalize)` is enough. The `normalized` boolean should be set to `true` if the embeddings loaded are not normalized previously.

```java
WordExplorer wordExplorerObject = new WordExplorer(Vocabulary vocabulary);
wordExplorerObject.calculateWordsPca(true);
```

### 2-D space evaluation

Now with the PCA values calculated, we can explore word lists to evaluate their proximity and better understand the context relationship between the words. 

The method of interest to achieve this task is:

```java
plot(List<WordList> wordLists);
plot(List<WordList> wordLists, int quantity);
```
You can pass multiple `WordList` objects to differentiate them in the resulting plot. In the second overloaded method, an `int` value can be passed to append to each `WordList` object '`quantity`' neighbors per word inside each `WordList`, resulting in a deeper exploration of the space.

The methds will produce a scatter chart displaying the position of the words and labels to identify them in the two-dimensional space.

#### Example code to word exploring to different word lists

```java
WordList poor = vocabularyObject.getWordList("Poor kernel", "poor", new String[] { "humble", "poorer", "need" });
WordList rich = vocabularyObject.getWordList("Rich kernel", "rich", new String[] { "wealthy", "affluent", "millionaire" });

wordExplorerObject.plot(Arrays.asList(poor, rich));
```
Which can result, depending in the _embeddings_ used, with:

![word_explorer_example](https://user-images.githubusercontent.com/56364297/218329512-4d7edd9d-8a0a-4c68-ae2e-f0a426cc60cb.png)

To gather more information with the neighbour words, a small change is all we need. Let's retrieve 2 neighbor words per word inside the word lists used:

```java
WordList poor = vocabularyObject.getWordList("Poor kernel", "poor", new String[] { "humble", "poorer", "need" });
WordList rich = vocabularyObject.getWordList("Rich kernel", "rich", new String[] { "wealthy", "affluent", "millionaire" });

wordExplorerObject.plot(Arrays.asList(poor, rich), 2);
```

Which this time result in a more populated chart with new words that we can use to deepen our word lists definitions
![word_explorer_example_with_neighbors](https://user-images.githubusercontent.com/56364297/218329678-607275b5-068c-4303-9aa6-824ad8937322.png)




 