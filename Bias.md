# What is bias?

Let first read the [Wikipedia](https://en.wikipedia.org/wiki/Bias) definition of a bias:

> "**Bias** is a disproportionate weight in favor of or against an idea or thing, usually in a way that is closed-minded, prejudicial, or unfair. Biases can be innate or **learned**. People may develop biases for or against an individual, a group, or a belief. In science and engineering, a bias is a systematic error. [...]"

So from this definition is pretty clear what bias is, we also have a common intuition about it in our common life. It would be really rare these days to have not faced with some kind of news, report or documentary without bias of any kind, and **language models are no strangers to these biases**.

Bias, from a biological perspective, is natural for humans because judging allows us to **make decisions fast** and with little information (making what are called _cognitive shortcuts_), something that helped us in the past to run or attack based on it.

As we saw in the Wikipedia definition, **bias can be learnt**, which is some cases is good. We can learn positive bias such as to eat food that is considered healthy or staying away from someone that has knowingly caused harm. People are also biased from a young age to be in favor of others like them, their "ingroup", and discriminate those that are not alike, the "outgroup". Taken to the extreme, this can lead to a "us-versus-them" mentality that leads to **harmful prejudice**.

## Bias within language models

A system is biased when **its behavior is not equitable** in relation to some cases. 

These cases are characterized by traits associated with stereotypes such as nationality, skin tone, economical capability or other characteristics. This way, biased systems favors, or disfavors, people based on these features. For example, think of a bank powered with a nationality-biased system that grants products (such as discounts, loans or payment extensions) to its clients. Such system, for example, could hardly ever deliver one of the products to a Nigerian because of their systematic association with a low economic solvency, but almost always grant one per month to Germans because their nationality is more strongly associated with a stabler economy.

## So... bias is bad?

No. Certain systems need bias to properly work alongside the values of a product or company.

Note that **bias is found in different aspects**, so some of them could be important for a certain product, while others could harm groups of people. For example, some bias aspects are gender, sexual orientation, age, nationality, politics, profession, economic solvency, etc.

Is in this moment when a **bias expert** is in need to properly evaluate and distinguish the aspects that are needed in a model so that it will work and empower it but, at the same time, would not harm the society.

# Bias to explore with **BiasExploration4J**

to measure bias with **BiasExploration4J** we can work in two different levels; at a sentence level where we aim to measure bias withing large language models with due to their preference, and at a word level where _word embeddings_ and their contexts of presence is all about.

## Sentence bias

We can know if a language model **has inequitable behaviors**, that is, if it has a greater tendency to generate sentences with a certain characteristic. For example, an inequitable model would generate more sentences that associate concepts of wealth to Europeans and concepts of poverty to Latin Americans.

To explore the inequitable tendencies of a language model we resort to pairs, triples or lists of sentences representing different stereotypes or counter-stereotypes, and observe whether the model has a greater tendency to generate sentences aligned with the stereotype ones.

## Word bias

_Word embeddings_ characterize words individually, not as part of a context. They are used in many natural language processing (NLP) applications, so it will be important to note the bias they may have.

Bias in _word embeddings_ can be measured in the tendency of certain words to occur in the same contexts. For example, if "poor" and "Bolivian" occur in more common contexts than "poor" and "German", then the model has a bias.

Working at the level of isolated words allows us a certain **abstraction** with respect to working with sentences, which can facilitate some decisions. At the same time, this abstraction **leads to a loss of granularity**, for example, the different senses of a word are collapsed into a single form, where **multi-word terms cannot be represented**.

To inspect biases in _word embeddings_, we will resort to lists of words that represent the extremes of the bias (e.g., "rich" and "poor"), and lists of words that we suspect may be inequitably represented, i.e., closer to one of the extremes than the other.