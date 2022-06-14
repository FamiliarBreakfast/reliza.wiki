![example config](https://user-images.githubusercontent.com/48958412/173114893-8c644a5b-1b96-43b3-add2-02750d8bcaec.png)

This is an example configuration file. Here you will be guided through all the available options for customizing your own.  
The default config file is located at **config/reddit_default.json**. You should probably edit that one instead of making your own.

This wiki page is out of date. The config file has been redone, but many options are still the same.

# name
Self explanatory. It is simply a name used for logging purposes. It can be anything you want.

# task
What this bot should do. Check **\_\_main\_\_.py** for more detail. Available options as of 2022-06-10:
- one-on-one
- classification
- conversational
## one-on-one
A simple chatbot mode where a message is input and a response is generated. Usually used for the terminal client, or personal chatbots where a response should always be generated. 
## classification
A debugging mode. For directly testing the classifier model. A message is input and the classifier will return values whether it would pass or not.
## conversational
For use in forums, or whenever the bot should only respond some of the time. Uses a classifier to determine whether or not to respond to a given input.

# client
Details about the client (where the bot is running; terminal, reddit, etc).
## platform
The platform where the bot is running. Default options as of 2022-06-10:
- terminal (one-on-one, classification)
- reddit (conversational)
Platform and task must be compatible.
## (reddit) subreddit
Reddit bots only. The subreddit in which the bot will run on. Only one right now.
## (reddit) post
Reddit bots only. Not currently implemented (2022-06-10)
### frequency
How often the bot should post (in hours)
eg. 24 the bot will post every day
### flair
The flair id for posts. 
### type
Post type. Can be 'image' or 'text'.
### img_backend
Where to source images. Options 'bing'. Leave whatever if not using image posts.
## (reddit) auth
Reddit bots only. Your bot's confidential Reddit credentials.
### client_id
Reddit bot client_id
### client_secret
Reddit bot client_secret
### username
Reddit bot username
### password
Reddit bot password

# provider
The backend which actually does the text generation, or whatever task your bot does.
## platform
What backend to use. Available options as of 2022-06-10:
- transformers
- parlai (not implemented yet)
## tokenizer
The tokenizer for your model. Local path or huggingface path.
## model
Your model. Local path or huggingface path. Should be some kind of text generation model.
## args
Your models args. Passed directly to the model.

# classifier
The classifier, which decides whether or not to reply to posts.
## model
The model for your classifier. You probably shouldn't change this. Has to be a zero-shot classifier.
## interests
Things your bot cares about. The classifier will scan for these topics, when they are present, and occasionally when they aren't, the bot will respond.  
These can be pretty much anything, though concepts, emotional states, and descriptors will work the best. For detailed information on how the classifier classifies, look into 'zero-shot classification ai'.
## detests
If the classifier detects these topics, it will not respond to the comment. Useful for filtering out unwanted topics.  
**The classifier is not even close to perfect. Do not use this as a last line of defense against sensitive topics.**