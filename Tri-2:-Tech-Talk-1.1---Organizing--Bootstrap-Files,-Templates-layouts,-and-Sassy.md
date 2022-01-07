# Layout and Design.
### Design Manager is responsible.

## Intentions with View and Thymeleaf and Layouts
* [Bootstrap starter template](https://getbootstrap.com/docs/5.0/getting-started/introduction/#starter-template)
* [layout.html](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/layout.html)
* Establishing consistent style across HTML, review [starter templates](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/resources/templates/starters)
* [Containers](https://getbootstrap.com/docs/5.0/layout/containers/), Grids , Cards,  Navbars
* head, style, script, body [overview]( https://padlet.com/jmortensen7/weblayout)
* [binary.html](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/frontend/binary.html) example and demo


## Dark Mode Example
* The Society standard requires Light and Dark design considerations for each page, review runtime menu
* Introduction to Sassy CSS (SCCS), this is used to support Dark Mode independent color overrides of Bootstrap, [custom.sccs](https://github.com/nighthawkcoders/nighthawk_csa/tree/master/src/main/resources/static/scss)
* Local storage and Java Script ([usage](https://github.com/nighthawkcoders/nighthawk_csa/blob/master/src/main/resources/templates/fragments/nav.html))


## Sassy CSS Installation Requirements
Install [node.js](https://nodejs.org/en/)
From Terminal in IntelliJ, MacOs requires "sudo" on 1st two commands
* npm install -g sass
* npm install --global less
* npm install bootstrap

### In .gitignore add lines...
'''
node_modules
/node_modules/.package-lock.json
/package.json
/package-lock.json
'''

### In IntelliJ Plugins add "File Watcher"

### IntelliJ Settings Tools-File-Watcher. configure SCSS
See Visual with Page