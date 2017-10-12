 # Welcome to the Project-Violet-Sloth wiki!   
  ![our mascot](http://i.imgur.com/C5eNyvo.jpg)

Violet Sloth 10/12/17

* isActive variable is not currently a boolean
	Decision: Switch to a 0 or 1 instead

* Should we include get previous days? 
	Potential Methods:
	* Count backwards?
	* Use UTC
	* GetSpecificDate

* For Sarah: Add a Sentence intent + Slots
       * Word of the day intent + Slots
       * Create getLanguageChoice intent for original LanguageChoice Slot value
       * Make new dynamo to store values: UniqueUser

* New Lambda setup: Create a Master lambda functions, and upload zip files of lambda functions as libraries

* Turn on Travis so builds merge automatically

* Ron's dream goal: Demo four different users with different language preferences (on same account)

```Ron's advice of the day: "Just make it work dammit"```


  
Sun, Aug 20 '17  
  
Possible skills to implement in our Alexa app:   
   
-**Word of the Day**  
	-Hear the word   
	-Hear the word in a sentence   
	-Ask for the word of the day for a given date     
 
   
	
-**Random word**   
	-Return from a list of words   
	-Offer an example of the word in a sentence      

   	

-**Spelling:**   
	-Ask how to spell a word   
	-Quiz game on spelling x number of words     
 
   

-**Common phrases**   
	-Ask to learn common phrases such as ‘help’, ‘hello’, how are you’, etc.     
   

-**Cards**   
	-Create cards for the Alexa app containing the text spoken by Alexa.   
	-Could also include an image of the TLO logo    
 
   

-**Multiple language support for non-English speakers**   
   

Initially, we can just do one or two popular learning languages, such as Arabic or Spanish, and go from there.  
   
It’s probably best to just implement Word of the Day, and Cards at first.   
   

## AWS Lambda 
We should use AWS Lambda so that we don’t have to use a web server.    
   
Lambda functions can be written in Node.js, Java, Python, or C#  
   
It seems as a group we are leaning towards Python. There are much more Java and Node.js libraries and resources, however.  
   
Here are some useful Python tools I have found:  
   
**Flask-Ask**   
	•	Has decorators to map Alexa requests and intent slots to view functions   
	•	Helps construct ask and tell responses, reprompts and cards   
	•	Makes session management easy   
	•	Allows for the separation of code and speech through Jinja templates   
	•	Verifies Alexa request signatures   

<https://github.com/johnwheeler/flask-ask>   
<https://alexatutorial.com/flask-ask/>   
   
**Zappa**   
A framework to easily build and deploy serverless web services with Python.   
<https://github.com/Miserlou/Zappa>   
   
**AWS Command Line Interface**    
The AWS Command Line Interface (CLI) is a unified tool to manage your AWS services. With just one tool to download and configure, you can control multiple AWS services from the command line automate them through scripts.   
<https://aws.amazon.com/cli/>   
   
   
   
## Tutorials   
<https://github.com/alexa/skill-sample-nodejs-feed>    Node.js RSS feed example   
<https://developer.amazon.com/alexa-skills-kit/alexa-skill-quick-start-tutorial>    Python skill tutorial     
<https://andrich.blog/2017/02/12/first-steps-with-aws-lambda-zappa-flask-and-python/>   Using AWS Lambda, Zappa, Flask and Python   
<https://developer.amazon.com/blogs/post/8e8ad73a-99e9-4c0f-a7b3-60f92287b0bf/new-alexa-tutorial-deploy-flask-ask-skills-to-aws-lambda-with-zappa>    New Alexa Tutorial: Deploy Flask-Ask Skills to AWS Lambda with Zappa   
<http://boto3.readthedocs.io/en/latest/guide/sqs.html>    Boto 3 Tutorial   
   
   
Mike suggested using RSS feeds to provide the words of the day, or also I believe he said he could be able to find the original excel sheets?   
  
  
## Sound file URLS for Arabic and Spanish:  
  
Arabic  
Sound URL for WOTD - word (Change ’00122’ to ’00001’-’00365’)    
<http://wotd.transparent.com/arabic/level-1/sound/00122_Arabic_WOTD_Words.mp3>   
   
Sound URL for WOTD - phrase (Change ’00122’ to ’00001’-’00365’)   
<http://wotd.transparent.com/arabic/level-1/sound/00200_Arabic_WOTD_Sentences.mp3>    
   
Spanish   
Sound URL for WOTD - word ( Replace ‘01023’ with ‘00001’-’01395’) ((Nearly 4 years worth!))    
<http://wotd.transparent.com/spanish/level-1/word/SPAxx_WOTD_01023.mp3>   
   
Sound URL for WOTD - phrase ( Replace ‘01024’ with ‘00001’-’01395’) ((Nearly 4 years worth!))    
<http://wotd.transparent.com/spanish/level-1/sentence/SPAxx_WOTD_01024.mp3>   

## Reference for Card Creation:  
   
<https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/providing-home-cards-for-the-amazon-alexa-app>  
  
  
## Testing!  
   
I have an echo dot we can do testing with, or we can use <https://echosim.io/>   
   
## Certification!    
    
In order to submit to the Alexa skill store, this checklist should be used:    <https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/alexa-skills-kit-submission-checklist#submission-checklist>   