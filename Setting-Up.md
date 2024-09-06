# First Project
Because Coffee is currently in a beta state, library prebuilds are not currently available. Luckily, building the library is simple and straightforward.

## Cloning the Repo
First, you must clone the Coffee repository into a folder. **You must have **[Git](https://git-scm.com/)** to do this.** Open your terminal and `cd` to the directory you want your project folder to be in (`cd <directory>`). Now run `git clone https://github.com/CoffeeLib/coffeelite.git <name of project>`. This will clone the base project files from the repository into the folder you want.
## Installing Packages
Building the library requires some prerequisite packages. You need [npm](https://www.npmjs.com/) for this step. We first need to install the **typescript** package to use the `tsc` command. Run `npm install -g typescript`. If this installs successfully, you should be able to run the `tsc` command after restarting the terminal. We now need to install **uglify-js**. Run `npm install -g uglify-js`. This package will minify the library build to run as fast as possible.
## Building the Library
Once you clone the repository, open the command line. **It should be a linux terminal (preferably debian based). Windows works too, but it's not tested currently.** Once the terminal is open, make sure your current directory is the root directory of your project (repo clone). Now just run the `make` or `make detailed` command in the terminal. This should build the library.
## Creating Project Template (Optional)
If you want to set up the base files quickly for your project, all you have to do is run `make new-project`. This will ask you if you want to erase the previous project to make a new one. **If you have an `index.html`, `main.js`, and `style.css` file set up already, be aware that answering yes will delete these files.**