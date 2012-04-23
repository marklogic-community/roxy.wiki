Roxy Deployer is a command line tool for scaffolding and deploying XQuery applications to MarkLogic Server. Help is available by running the ml command with no parameters:

<pre>
> ml
</pre>

##Bootstrap
Roxy Deployer can automatically create all your forests, databases, app servers, users, and roles for you. You provide the settings via build.properties and (local|dev|prod).properties and the ml-config.xml file. Roxy deployer uses these values to create the necessary configuration on one or more servers.

**Example of bootstrapping to your local box**
<pre>
> ml local bootstrap
</pre>

##Wipe
You can "uninstall" your application from a MarkLogic server with Roxy Deployer. All traces of your application will be removed from the server.

**Example of wiping your application from the dev box**
<pre>
> ml dev wipe
</pre>

##Deploying source code
You can deploy your XQuery modules to a MarkLogic modules database. By default, all files under $roxy/src are deployed except for test files. Test files are only deployed if you have a test environment configured and only for non-production environments.

**Example of deploying source code to your development box**
<pre>
> ml dev deploy modules
</pre>

##Erasing deployed source code
You can remove all the code from your modules database with a single command. Be warned that this is potentially destructive in the wrong hands.

**Example of wiping clean your modules database**
<pre>
> ml local clean modules
</pre>

##Deploying content
You can deploy content to your content database. By default, all files under $roxy/data are deployed.

**Example of deploying content to your local database**
<pre>
> ml local deploy content
</pre>

##Erasing deployed content
You can remove all the data from your content database with a single command. Be warned that this is potentially destructive in the wrong hands.

**Example of wiping clean your content database**
<pre>
> ml local clean content
</pre>

##Unit Testing
You can invoke your Roxy Unit Tests with the Deployer.

**Example of invoking unit tests on your local ML instance**
<pre>
> ml local test
</pre>