The following steps will walk you through incorporating the Zend ABAC ACL module into an existing Zend Framework to be used to control access to the various modules it may host.

# Backup your current Zend PHP Framework Applications Directory

What should always be the first step in any changes in software development may not always be obvious to new programmers. Before attempting to install this or any other module into your current framework, always backup the current working set. It is most highly recommended that you install the module in a copy of your current framework in a separate development environment. 

# Install the Doctrine ORM Module

* If you do not have the Doctrine ORM Module installed in your Zend Framework already, you can follow the steps for installation of the Doctrine ORM module shown in the ReadMe at the bottom of the [Doctrine GitHub Page](https://github.com/doctrine/DoctrineORMModule).
* If you want to further customize the behavior of the ACL, a basic understanding of the Doctrine ORM Module is essential. All the data entities that are persisted in the database by this module use the Doctrine ORM Module to do so.

# Download the current ZIP archive of the files

* Point your web browser to the Code page for this project at the [GitHub Code Page Link](https://github.com/decmade/zendAbacAcl)
* Select the "Download ZIP" button in the top right corner of the main project page 
    ![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/acl_download.png)
* Your web browser will go through it's file download process and you will have the ZIP file in the folder that you have chosen to send your downloads to. If you do not understand the latter sentence without me providing more clarification, **STOP! Get Help!** 

# Extract the ZIP files into a folder 

* The specific steps involved with this process are dependent upon your operating system and how it handles ZIP files. Generally speaking, this process involves right-clicking on the ZIP file and choosing an option to "Extract ..." the contents from the context menu that appears beside it as the screenshot below shows from a Windows 10 OS:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/extract.png)


# Add ACL tables to the database with a superuser account for administration:
* open the database that your Doctrine ORM configuration points to as your persistent storage for your site
* run the following table creation scripts which was done in MySQL during development

```sql

CREATE TABLE `acl_user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `added` datetime NOT NULL,
  `removed` datetime DEFAULT NULL,
  `identity` varchar(30) COLLATE utf8_unicode_ci NOT NULL,
  `credential` varchar(60) COLLATE utf8_unicode_ci NOT NULL,
  `status` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UNIQ_AA9FB75A6A95E9C4` (`identity`)
) ENGINE=InnoDB AUTO_INCREMENT=15 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `acl_attribute` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `userid` int(11) DEFAULT NULL,
  `added` datetime NOT NULL,
  `removed` datetime DEFAULT NULL,
  `name` varchar(30) COLLATE utf8_unicode_ci NOT NULL,
  `value` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`id`),
  KEY `IDX_8D7FD9CEF132696E` (`userid`),
  CONSTRAINT `FK_8D7FD9CEF132696E` FOREIGN KEY (`userid`) REFERENCES `acl_user` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=21 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

CREATE TABLE `acl_session` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `userid` int(11) DEFAULT NULL,
  `added` datetime NOT NULL,
  `removed` datetime DEFAULT NULL,
  `ipAddress` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `expires` datetime NOT NULL,
  PRIMARY KEY (`id`),
  KEY `IDX_BB74DE17F132696E` (`userid`),
  CONSTRAINT `FK_BB74DE17F132696E` FOREIGN KEY (`userid`) REFERENCES `acl_user` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=24 DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```
You can also use the [Dortine ORM Schema Tool](http://doctrine-orm.readthedocs.org/projects/doctrine-orm/en/latest/reference/tools.html) to create the database tables if you are comfortable with those console commands.

In order to be able to log in as the default superuser 'dev' and administer the module, you will need to insert the following data at minimum:

```sql
INSERT INTO 
   `acl_user` 
(
   added,
   removed,
   identity,
   credential,
   status
)
VALUES 
(
   now(),
   NULL,
   'dev',
   '$2y$10$q6mjNmbgH7qSB8W7UsJbfOETJo57aKimzD/ITgeCD3OQ4FuPKacbW',
   1
);

INSERT INTO 
   `acl_attribute` 
(
   userid,
   added,
   removed,
   name,
   value
) 
VALUES 
(
   1,
   now(),
   NULL,
   'siteadministrator',
   '1'
);

```
This will add the 'dev' user with a default password of 'password' and assign it the 'siteadministrator' attribute set to a value of '1'. The 'siteadministrator' attribute is a mandatory one for having access to import user and attribute data. Any user with the 'siteadministrator' attribute set to '1' will be able to affect the permissions of other users.

# Copy the Module Into Your Framework

* Open the extracted files and navigate to: zendAbacAcl-master\module
* Open the file structure for your existing Zend Framework web application and navigate to its "module" directory
* Copy the "Acl" folder from the downloaded files into your Zend web application's "module" directory

# Activate the Module In Your Framework
* Open the file structure for your existing Zend Framework web application and navigate to its "config" directory
* Open the "application.config" file
* add the "Acl" module to the $modules array as show below:
![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/activate-module.png)
* save the file

**The module is functionally installed after completing this step, however, in order to interface with it and see feedback from it we need to install the User Button and message display elements into the site's layout.**

# Add User Button to your default layout
* The main Application module of your Zend web application defines the default layout of your site in its directory structure at the following:
    [Your Site's Root Folder]\module\Application\view\layout\layout.phtml
* To add the User Button to the navigation bar at is shown on the ![Demo](http://demo.zendabacacl.net) page, you will need to insert the following code into the layout file:

```html
     <!--  adding navbar content to the right of the menu, do this -->
     <ul class="nav navbar-nav pull-right">
          <li class="navbar-btn"><?php echo $this->userBadge; ?></li>
     </ul>
```
***The code should be nested inside the "nav" tags for the "navbar" as follows:***

```html
        <nav class="navbar navbar-inverse navbar-fixed-top" role="navigation">
            <div class="container">
                <div class="navbar-header">
                    <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                        <span class="icon-bar"></span>
                        <span class="icon-bar"></span>
                        <span class="icon-bar"></span>
                    </button>
                    <a class="navbar-brand" href="<?php echo $this->url('home') ?>"><img src="<?php echo $this->basePath('img/zf2-logo.png') ?>" alt="Zend Framework 2"/>&nbsp;<?php echo $this->translate('Skeleton Application') ?></a>
                </div>
                <div class="collapse navbar-collapse">
                    <ul class="nav navbar-nav">
                        <li class="active"><a href="<?php echo $this->url('home') ?>"><?php echo $this->translate('Home') ?></a></li>
                    </ul>

                    <!--  adding navbar content to the right of the menu, do this -->
                    <ul class="nav navbar-nav pull-right">
                    	<li class="navbar-btn"><?php echo $this->userBadge; ?></li>
                    </ul>

                </div><!--/.nav-collapse -->
            </div>
        </nav>
```

**Note that the list containing the User Button starts *AFTER* the list of your menu items on the site but inside of the nav-bar-collapse div tags:**

```html
     <div class="collapse nav-bar-collapse"> 

      [menu items list here]

      ... 

     <!--  adding navbar content to the right of the menu, do this -->
     <ul class="nav navbar-nav pull-right">
          <li class="navbar-btn"><?php echo $this->userBadge; ?></li>
     </ul>

     </div>
```

**This is important for Twitter Bootstrap formatting and rendering. If you do not do it this way or some better way, it will align the User Button in a weird way on top. An example of this is below:**

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/bad-wrap.png)

## Add feedback messages into main layout
* The feedback messages should be inserted in the body of the HTML in the layout.phtml file inside the same div as the content is placed to render as designed like in the example below:
```
<!--  add flash messages for user feedback -->
        	<?php echo $this->aclMessages; ?>
            <?php echo $this->content; ?>
```
# All Done!!
Now you can start setting permissions on routes and importing users and attributes according to your access control strategy.

