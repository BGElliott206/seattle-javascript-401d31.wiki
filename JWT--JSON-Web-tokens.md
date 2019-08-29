# JSON Web Tokens

JWT is an open standard that defines and compact and self-containing way for securely transmitting information between parties as a JSON object.  The information can verified and trusted becasue it is digitally signed. They can be signed with a secret or public/private key pair using RSA or ECDSA.

JWT can be encryted to provide secrecy between parties.  Signed tokens verify the integrity of claims contained within it.  Encrypted tokens hide those claims from other parties.

When should we use JWT?  Authorization is the most common scenario with which JWT is used.  Once logged in, the user will have access routes, services, and resources that are permitted with that token. 

Information exchange is another way to use JWT.  Because JWT can be signed it is more secure and can ensure the users are who they say they are.