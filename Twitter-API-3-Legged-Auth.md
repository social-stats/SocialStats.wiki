1. Using Twitters Node client, execute ```twitter.getOAuthRequestToken(oauth_one)```

2. Access ```https://api.twitter.com/oauth/authorize?oauth_token={token}```



3. Using oauth_verifier from step 2, make a post request using the following format: <br /> ```https://api.twitter.com/oauth/access_token?oauth_consumer_key={}&oauth_token={}&oauth_verifier={}```
4. Using the token secret and access token from the social stat dashboard, make any request requiring user context. <br /> 
Example: ```https://api.twitter.com/1.1/statuses/mentions_timeline.json?oauth_consumer_key={consumer_key}&oauth_token={oauth_token}```. Authorization header requires: consumer key, consumer secret, access token and token secret.