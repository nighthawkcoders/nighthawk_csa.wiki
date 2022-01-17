# Welcome to the SASS wiki! Here, you will learn everything you need to know about SASS!

![image](https://user-images.githubusercontent.com/72889453/149642880-22b11bab-1c1c-4741-999b-77c1697ce1ec.png)

# SASS Prerequisites
## Downloads / Command Prompt Lines
* First, you will want to download node.js [here](https://nodejs.org/en/) (just download the LTS version), as we will be utilizing npm (a tool needed to be installed that's part of node) to actually install sass.
* This line of code is just used to check that you actually have npm installed :
```
npm
```
* Next you will use this line to actually install sass :
```
npm install -g sass
```
* Once finished, you will want to go to the corresponding folder where your styles.scss is stored and run this line of code for it. It's basically going to watch the scss file for changes and apply them to the css file. (If you are having trouble go to your command prompt and then access the subsequent folder to run this line).
```
sass styles.scss:styles.css --watch
```
## Required Plugins
* You will need the SASS and File Watchers Plugins. To download them, press Ctrl + Alt + S and access the plugin page by searching for it like this:
![image](https://user-images.githubusercontent.com/72889453/149644645-20580741-9620-4c74-a8bd-81b82ad96559.png)
* With the file watchers plugin, you will now be met with this message at the top of your scss file. Make sure to press yes.
![image](https://user-images.githubusercontent.com/72889453/149644529-33be63b7-784b-4cf5-a754-783f8db792f6.png)
* You will then probably be greeted with this window/ if not go to file watchers to create a new file watcher. The settings should look as follows, make sure you enable it afterwards by clicking on the checkbox:
![image](https://user-images.githubusercontent.com/72889453/149644894-6343b09a-8625-47bd-b3e5-e3d912ca0aee.png)
* Afterwards, underneath your scss file you should have a styles.css file and a styles.css.map file like this:
![image](https://user-images.githubusercontent.com/72889453/149644561-e4e1080c-b5c1-4c2d-9219-67709e68c47f.png)

# The Real Deal

### Author Charlie

