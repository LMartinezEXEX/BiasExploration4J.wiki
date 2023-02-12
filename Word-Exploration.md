Graphical output allows us to better understand and evaluate things. With word exploration we aim to discover words and distances between them in a 2-D plane manner, but before going in-depth with the classes and functionalities for this we need to introduce an important concept:

# Word list

A word list, as the name suggests, is a collection of words that grouped together may define a specific concept.

Word lists are a core concepts when exploring bias withing word embeddings because is our only way of defining different aspects of it (as we mentioned in [So... bias is bad?](https://github.com/LMartinezEXEX/BiasExploration4J/wiki/Bias#so-bias-is-bad)) to explore.

[`UncheckedWordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/UncheckedWordList.java) is our inmmutable Java class that represents this idea of a list of random words. Instantiation of this class is pretty forward, you just need to give it a title which will help you work and manipulate it and, as expected, a list of words.

```java
new UnechekedWordList(String title, List<String> wordList);
```

Whit an instance of this class, you can add words to the list, and retrieve copies of it as needed:

```java
boolean added            = uncheckedWordListObject.add(String word);
boolean added            = uncheckedWordListObject.add(List<String> words);
List<String> listOfWords = uncheckedWordListObject.getWordList();
String title             = uncheckedWordListObject.getTitle();
```

> **Note**: <br>
> After adding a word to the word list you wont be able to remove it.

You can also iterate over the different words within the word list with a enhanced for-loop:

```java
for (String word : uncheckedWordListObject) {
   System.out.println(word);
}
```

This class would be of use in our sentence level bias exploration. When working at a word level with _word embeddings_, we are limited with the available words that our resource contains, to overcome this, when we load our file with a `DataLoader` instance we can generate a `Vocabulary` object that would help us to constraint the possible words used on our word exploration word lists.

Lets start first to learn how to load our _word embeddings_.

# Loading _word embeddings_

The [`DataLoader`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/DataLoader/DataLoader.java) abstract class is our way to go in order to load and retrieve the word embeddings from a resource (such as a `.vec` extended file or binary, `.bin` extended).

As an abstract class you can not instantiate it, the decision behind it is to give autonomy to the users and how they save and work with their _word embeddings_ resource. Currently, we provide a simple child class to load `.vec` extended files (a convention format to save _word embeddings_), this is the `VecLoader` class.

As an extension of `DataLoader` it implements the abstract `loadDataset(Path path)` method in order to retrieve the _embeddings_ from the given `path`.

```java
Path embeddingPath = Paths.get(../path/to/embeddings.vec)

VecLoader loader = new VecLoader();
loader.loadDataset(embeddingPath);
```

Although for convenience you can shorten the code by supplying the `path` when instantiating the class:

```java
Path embeddingPath = Paths.get(../path/to/embeddings.vec)

VecLoader loader = new VecLoader(embeddingPath);
```

With our data loaded we can now generate the vocabulary used to explore words and bias.

> **Note**: <br>
> When a `DataLoader` instance has loaded the file with a call to `loadDataset(...)` we call it a _pre-loaded_ instance. Also note that the instantiation of the `VecLoader` class passing the path as a parameter gguarantees a _pre-loaded_ `DataLoader` instance.

> ⚠️ **Important**: <br>
> Currently, `DataLoader` allows to use the same object to load different sources multiple times, though it will clean the previous loaded data each time, i.e., the last file loaded with `loadDataset(...)` will be the _embeddings_ used when instantiating a `Vocabulary` object, and thus the available vocabulary to use in the exploration made with said vocabulary.

# Generating a vocabulary

A vocabulary is a list of [`Word`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/Word.java) extended objects that encapsulate the string representation, the embedding representation, the projections values that would be used to plot it at the user's convenience, and other necessary data.

To generate it, a _pre-loaded_ `DataLoader` instance is requiered or a map (`Map<String, double[]>`) that stores the word and it's embedding representation as the key-value pair.

```java
new Vocabulary(DataLoader data);
new Vocabulary(Map<String, double[]> embeddingsMap);
```

With a vocabulary you are now able to do word and bias explorations, also can check the presence of words within it, filter from a list the ones available to use or even get the [`EmbeddedWord`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/EmbeddedWord.java) object from the word you want.

```java
boolean isInVocab         = vocabularyObject.contains(String word);
List<String> filteredList = vocabularyObject.filterInVocab(List<String> words);
EmbeddedWord word         = vocabularyObject.get(String word);
```

More important, with a vocabulary object you are able to generate [`WordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/WordList.java) objects. These kind of word lists are similar to the `UncheckedWordList` but they differentiate by the fact that the words that can be inside a `WordList` object must be contained inside the `Vocabulary` objects where it is originated.

This way, with `WordList` we have control over the words we want to explore, for which we need their embedding, they exist in our vocabulary, discarding a lot of check methods to be called.

# Building WordList objects

The main method to instantiate a [`WordList`](https://github.com/LMartinezEXEX/BiasExploration4J/blob/main/src/main/java/com/biasexplorer4j/WordExploration/Vocabulary/WordList.java) is with a `Vocabulary` object is:

```java
vocabularyObject.getWordList(String title, String word, String... words)
```

As with a `UncheckedWordList`, a title is needed to name the group of words, and an array of words. Only the ones present in the `vocabularyObject` itself would be finally added to the generated `WordList`.

> **Note**: <br>
> The method signature requires at least one word to be passed to generate the `WordList` object.

Unlike `UncheckedWordList`, you can not manually add words to a `WordList` object, if possible it would violate the preconditions of the class and strange words without _embeddings_ loaded could be added. To do so, the same `Vocabulary` object used to generate the `WordList` is needed to add new words:

```java
WordList wordListObject = vocabularyObject.getWordList("Age", "young", new String[] { "old", "adult", "child" });
boolean added = vocabularyObject.add(wordListObject, Arrays.asList("elderly", "adolescent"));
boolean added = vocabularyObject.add(wordListObject, "retired");
```

 