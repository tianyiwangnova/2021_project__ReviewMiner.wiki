***
## **ReviewMiner**

_class_ **ReviewMiner**_(df: pd.DataFrame = None, id_column: str = None, review_column: str = None)_

***


## **Parameters:**

**df: _pd.DataFrame, default=None_**

a data frame where each row is a comment/review; The data frame should have at least an ID column that stores the unique IDs of the comments, and a review column where the actual comments/reviews are stored. You can initialize the class without `df` if you just want to use some of its methods to analyze external datasets. You can assign values to `df` later by `<class>.df = <your_data_frame>`.

**id_column: _str, default=None_**

the name of the column that stores the unique IDs of the comments.

**review_column: _str, default=None_**

the name of the column where the actual comments/reviews are stored.

***


## **Methods:**
### one_time_analysis (report_interval: int = None)

One time analysis to display popular aspects and opinions, distribution of sentiment scores of each comment, sentiment scores for common aspects, and aspects with the most negative comments.

* Parameters: 

**report_interval:** _int, default=None_

It might take quite a while to extract the aspects and opinions if the dataset is very large. When extracting all the aspects and opinions, the function will report progress for every `report_interval` comments. When there're more than 500 comments and there's no specified report interval, the function will report progress every 10% of the comments. When there's no more 500 comments and no specified report interval, the function will only report when it finishes for all the comments.

<br>

### aspect_extractor(sentence: str)

Extract aspects (noun phrases and nouns) from a sentence

* Parameters: 

**sentence:** _int_

The sentence for analyzing

* Returns:

**candidate_aspects:** _list_

a list of aspects in the sentence

<br>

### aspect_opinion_for_one_comment(comment: str)

Extract aspects and opinions for one comment (which can consist of many sentences)

* Parameters: 

**comment:** _int_

The sentence for analyzing

* Returns:

**aspect_opinion_dict:** _dict_

a dictionary with the aspects as keys and the opinions wrapped up as a single string of words separated with ' ' e.g. `{'bedroom': 'sunny spacious', 'wardrobe': 'beautiful'}`

<br>

### aspect_opinon_for_all_comments(report_interval: int)

Extract aspects and opinions for all the comments in a pandas dataframe. The function will drop the rows with `nan` comments.

* Parameters: 

**report_interval:** _int, default=None_

It might take quite a while to extract the aspects and opinions if the dataset is very large. When extracting all the aspects and opinions, the function will report progress for every `report_interval` comments. When there're more than 500 comments and there's no specified report interval, the function will report progress every 10% of the comments. When there's no more 500 comments and no specified report interval, the function will only report when it finishes for all the comments.

* Returns:

**df_with_aspects_opinions:** _pd.DataFrame_

A pandas dataframe with comment id, reviews and the string version of the `aspect_opinion_dict` that has the aspects and opinions of the comments.

**aspects_opinions_df:** _pd.DataFrame_

A pandas dataframe with 2 columns: `aspects`, `opinions`. The column `aspects` has the all the aspects in the review data. The column `opinions` has the opinion words collected for each of the aspects. The dataframe is sorted by the numbers of opinion words (can have replicates since we are collecting all the opinion words) in descending order.

<br>

### most_popular_opinions(self, aspect: str, num_top_words: int = 10) 

Collect the most popular opinion words for an aspect.

* Parameters: 

**aspect:** _str_

The aspect for analyzing.

**num_top_words:** _int, default=10_

Numbers of most common opinions to collect.

* Returns:

**aspect_plot:** _pd.DataFrame

A pandas dataframe to show the most popular opinions words and the proportions of people using them to describe the aspect.

<br>

### single_aspect_view(aspect: str, num_top_words: int = 10, change_figsize: bool = True, xticks_rotation: int = 45)

plot popular opinions around an aspect; For example, we are interested in what people say about "staff",
        We pick the top n popular words people used to describe staff and calculalte among those who have expressed
        opinion towards "staff", how many percentage of them used certain words;
        The output will be a bar chart that shows the most popular opinion words associated with the aspect, and
        their proportions.

* Parameters:

**aspect:** _str_

The aspect for analyzing.

**num_top_words:** _int, default = 10_

Numbers of most common opinions to display.

**change_figsize:** _bool, default = True_

Change the figsize or not. If `True`, the figsize will be `num_top_words * 5`.

**xticks_rotation:** _int, default = 45_

The rotation degree for xticks in the chart.

<br>

### popular_aspects_view()

Quick plot: single_aspect_view for the top 9 aspects.

<br>

### sentiment_for_one_comment(comment: str) 

Calculalte sentiment score for one comment ==> the mean of (polarity * subjectivity) for each sentence
        (if the sentence has a non-zero polarity).

* Parameters:

**comment:** _str_

The comment (which can consist of multiple sentences).

* Return

**result:** _float_

The sentiment score of the sentence.

<br>

### overall_sentiment()

Plot the histogram of the sentiment scores for all the comments.

<br>

### sentiment_for_one_aspect(aspect: str)

Return the average sentiment score for an aspect;
        Average sentiment score: the average of the sentiment scores of the opinion words.

* Parameters:

**aspect:** _str_

the aspect for analyzing.

* Returns: 

**aspect_sent_score:** _float_

the average of the sentiment scores of the opinion words.

<br>

### aspects_radar_plot(aspects: list)

Plot the sentiment score radar chart for designated aspects.

* Parameters:

**aspects:** _list_

A list of aspects to visualize.

<br>

### return_all_negative_sentences()

Return all negative sentences in the reviews data.

* Returns:

**negatives:** _list_
All negative sentences in a list.

<br>

### negative_comments_by_aspects()

* Returns:

**result:** _dict_

A dictionary where keys are the aspects and values are the sentences associated with the aspects.

<br>

### negative_comments_view()

Barplot on the numbers of negative sentences of each aspect

<br>

### return_negative_comments_of_aspect(aspect: str)

Return all the negative comments related to an aspect in a list

* Parameters:

**aspect:** _str_

The aspect for analyzing.

* Returns:

A list of all the related negative comments; Will return an empty list if there's no negative comments













