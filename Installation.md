# Installing the Zend ABAC ACL Module

## Backup your current Zend PHP Framework Applications Directory

What should always be the first step in any changes in software development may not always be obvious to new programmers. Before attempting to install this or any other module into your current framework, always backup the current working set. It is most highly recommended that you install the module in a copy of your current framework in a separate development environment. In the spirit of words of the hip hop artist Juvenile, when attempting to install this module into an existing directory structure of working PHP applications, "your better back that thang up!".

## Install the Doctrine ORM Module

* If you do not have the Doctrine ORM Module installed in your Zend Framework already, you can follow the steps for installation of the Doctrine ORM module shown in the ReadMe at the bottom of the [Doctrine GitHub Page](https://github.com/doctrine/DoctrineORMModule).
* If you want to further customize the behavior of the ACL, a basic understanding of the Doctrine ORM Module is essential. All the data entities that are persisted in the database by this module use the Doctrine ORM Module to do so.

## Download the current ZIP archive of the files

* Point your web browser to the Code page for this project at the [GitHub Code Page Link](https://github.com/decmade/zendAbacAcl)
* Select the "Download ZIP" button in the top right corner of the main project page 
    ![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/acl_download.png)
* Your web browser will go through it's file download process and you will have the ZIP file in the folder that you have chosen to send your downloads to. If you do not understand the latter sentence without me providing more clarification, **STOP! Get Help!** 

## Extract the ZIP files into a folder 

* The specific steps involved with this process are dependent upon your operating system and how it handles ZIP files. Generally speaking, this process involves right-clicking on the ZIP file and choosing an option to "Extract ..." the contents from the context menu that appears beside it as the screenshot below shows from a Windows 10 OS:

![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/extract.png)

## Copy the Module Into Your Framework

* Open the extracted files and navigate to: zendAbacAcl-master\module
* Open the file structure for your existing Zend Framework web application and navigate to its "module" directory
* Copy the "Acl" folder from the downloaded files into your Zend web application's "module" directory

## Activate the Module In Your Framework
* Open the file structure for your existing Zend Framework web application and navigate to its "config" directory
* Open the "application.config" file
* add the "Acl" module to the $modules array as show below:
![screenshot](http://www.zendabacacl.net/wp-content/uploads/2016/04/activate-module.png)
* save the file

**The module is functionally installed after completing this step, however, in order to interface with it an see it working we need to install the User Button and message feedback elements into the site's layout.**

## Add User Button to your default layout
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
* The feedback messages should be inserted in the body of the HTML in the same div as the content to render as designed as shown below:
```
<!--  add flash messages for user feedback -->
        	<?php echo $this->aclMessages; ?>
            <?php echo $this->content; ?>
```
## All Done!!
Now you can start setting permissions on routes and importing users and attributes according to your access control strategy.

