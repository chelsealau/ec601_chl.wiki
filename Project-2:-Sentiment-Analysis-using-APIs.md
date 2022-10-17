# USER STORIES
I want to be able to use this application to analyze the sentiment(polarity) of a concept amongst Twitter users. 

I want to be able to conduct research on public opinion of key concepts using this program that could be valuable in applications such as marketing. 

# MVP 
Given a keyword and Twitter API credentials from the user, the minimum viable product version of this program will be able to produce an average polarity value of the first 100 items returned by a search for tweets containing the keyword. 

# DESIGN
The design of this program is very simple. The user inputs the keyword they would like to analyze the sentiment for, along with their Twitter API credentials. Requiring the user to input their credentials was decided as a security measure, since keys/secrets should never be hard coded or included in a public space.

The sentiment analysis is then conducted in three components:
* Tweet retrieval
* Individual sentiment calculation 
* Sentiment score averaging

Tweet retrieval is done using the Twitter API and its search method as well as its Cursor objects. A list of tweets is returned. 

Individual sentiment calculation is done to every tweet in the tweet list by using the Textblob NLP library and its sentiment property. A list of the polarity values for each tweet is returned. 

Finally, a mean is taken of the list of polarity values and that value is returned.

