#Documentation Tool: phpDox
## phpDox is a documentation generator of our project because we use PHP for our project. The main focus is on moving the generated documentation with additional details like code coverage, complexity information and so on.
#Click the link and download the phpDox:
http://phpdox.de/releases/phpdox.phar

#We can also immediately use the PHAR after you have downloaded it. Click the link given below:
http://phpdox.de/releases/phpdox.phar
#Configure:
## We need to write an XML configuration file for your project in order to use phpDox. The command helps with this task by generating a skeleton configuration file.
#For the purpose of this tutorial we use the following minimal example:
###( <?xml version="1.0" encoding="utf-8" ?> )
### <phpdox xmlns="http://xml.phpdox.net/config"> 
### <project name="Example" source="${basedir}/src" workdir="${basedir}/build/api/xml"> 
### <collector backend="parser" /> 
### <generator output="${basedir}/build/api"> 
### <build engine="html" output="html"/> 
### </generator> </project> </phpdox>

#Run:
## When you invoke phpDox in a directory that has a file named “php.xml” it will automatically be used
