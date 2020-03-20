You're making an app and it's supposed to get data from Panoptes.

Step 1: Create a user in Panoptes with the permissions that you want the app to have.
Step 2: Log in as this user and go to https://panoptes.zooniverse.org/oauth/applications.
Step 3: Create a new application. 
Step 4: Put in the name, redirect URIs, and permissions. When you create it, you will get an application id and a client secret.
Step 5: Put these in environment variables.
Step 6: Put also your sign-in credentials for the user you made the app with into environment variables.
Step 7: Implement your oauth using the instructions for your client framework (for example, in django-rest, that's social auth). Now users can sign into your client app.
Step 8: At request time, check that the signed in user has the access rights to do whatever they're asking to do. If they don't, spit out a 401 UNAUTHORIZED error. If they do have access, move forward with the request. You no longer need their credentials for the remainder of the code flow.
Step 9: When it is time to do the thing the user wanted to do with Panoptes, re-authenticate withe the APP's credentials (not the user's) and do the thing. 