## Source code
Get the source code from repository, Wolf publishes source in two rolling branches:
  * The [release branches](https://github.com/WolfSource/Wolf.Engine/releases) is extensively tested and makes a great starting point for learning how to use Wolf Engine or making your own real time application or games.
  * The master branch which is the original source and may be buggy.`git clone https://github.com/WolfSource/Wolf.Engine` or **fork** a copy of Wolf into your github account.
  * I recommend [SmartGit](http://www.syntevo.com/smartgit/) as cross platform git client.  
    * Note for **linux** developers, after download it, run following commands:
      * first install git 
        * `sudo apt-get update` 
        * `sudo apt-get install git`
      * `cd ~/smartgit/bin/`
      * `sudo chmod +x ./smartgit.sh`
      * enter your ubuntu password if asked 
      * in case you face with following error: **No java environment found (JRE 1.8 or higher required)**, do following steps:
        * `sudo apt-get install openjdk-8-jre`
        * `gedit ~/path-to-smartgit/bin/smartgit.vmoptions`
        * add following text `jre="/usr/lib/jvm/java-8-openjdk-amd64/jre/"`
        * now run smartgit `./smartgit.sh`

Now, you have the source code of Wolf, then run **install.sh** (for linux and Mac) or **install.cmd** (for Windows) from root folder, this script will unpack all dependencies and build the project.
