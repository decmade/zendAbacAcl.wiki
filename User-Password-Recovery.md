With this initial revision of the module, there is no defined password recovery process. This is not entirely due to oversight, but to my own internal debate. I am not certain if I would like to implement a user self-service approach, which would involve making the user data include an email address, which would affect imports and import validation routines. In some cases, I can imagine a developer wanting to create users for a framework where they do not necessarily know the users' email addresses.

The other option is to provide an administrative interface that lists all users and gives a site administrator the ability to set the password for a given user. This approach has the downfall of being high maintenance and also gives the site administrator even more power to perform malicious tasks if they desire to.

I am currently keeping my eyes and ears open for that "a ha" approach that I really like. I will continue to research this use case and see how other developers have approached it and their reasoning.

This will be addressed in the next revision.