With this initial revision of the module, there is no defined password recovery process. This is not entirely due to oversight, but to my own internal debate. I am not certain if I would like to implement a user self-service approach, which would involve making the user data include an email address, which would affect imports and import validation routines. In some cases, I can imagine a developer wanting to create users for a framework where they do not necessarily know the users' email addresses or they do not have emailing capabilities on their web server.

The other option is to provide an administrative interface that lists all users and gives a site administrator the ability to set the password for a given user. This approach has the downfall of being high maintenance and also gives the site administrator even more power to perform malicious tasks if they desire to. My biggest concern here is the maintenance issue. 

I prefer the user self service approach, but it's prerequisites worry me. For that reason, I am leaning towards the site administrator support option.

I am currently keeping my eyes and ears open for that "a ha" factor or approach that I really like. I will continue to research this use case and see how other developers have approached it and their reasoning.

This will be addressed in the next revision. In the mean time, a work around for a site administrator involves entering the database storage behind the application and locating the user in the "acl_user" table. The administrator will need to use a SQL command to copy the value of the "credential" column from a user where the password is known and update the credential of the user that needs the password assistance to equal that value. From there, the site administrator can log in as the affected user and change the password to a default.

A proactive approach can be to watch the encrypted value set for new users after an import and to copy that value somewhere safe so that i can be inserted into the credential columns of forgetful users later.

I apologize for this inconvenience and welcome any developers with experience with this use case to beat me to it.