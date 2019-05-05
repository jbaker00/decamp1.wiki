Welcome to the decamp1 wiki!
How to set up src code
* clone the repository -git clone https://github.com/jbaker00/decamp1.git
* install cocopods if you do not have it already - https://cocoapods.org. $ sudo gem install cocoapods
* edit the Podfile to point to your src directory (change from /Users/jbaker/code/myGIt/ to your directory)
* change the iOS version min to your build environments setting (8.0 as of the writing of this wiki)
* run pod install (if you don't have it installed, but run in the decamp directory) or run pod update in the decamp directory if you have cocopods already setup on your system
* open the workspace not the project file
* build and run (there are many warnings based on upgrades to packages or deprecated function feel free to fix these and check them in post CR)