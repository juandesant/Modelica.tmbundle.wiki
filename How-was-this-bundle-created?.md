As indicated in the [acknowledgements][ack], this bundle has been created from a SublimeText bundle, through the use of the [textmate-to-sublimetext project][subl2tm] by @srbs.

[ack]: wiki/Acknowledgements
[subl2tm]: https://github.com/srbs/textmate-to-sublime-converter

Here's a walkthrough of what to do to create a new TextMate bundle from a Sublime Text one.

### Installing Ant

The TextMate to Sublimetext (and viceversa) converters need Apache Ant. You can install Apache Ant with the following steps (assuming you have a working command-line Java installation):

1. Get a binary release of Apache Ant
   * You can get one release from their [Binary Distribution page][ant]. Any [modern release][currentant] will work.
1. Assuming your file is called `apache-ant-1.10.1-bin.zip` and in your `~/Downloads` folder, you need to uncompress it, and move the `apache-ant-1.10.1-bin` folder to `/usr/local`:
    `unzip ~/Downloads/apache-ant-1.10.1-bin.zip`
    `sudo mv -v ~/Downloads/apache-ant-1.10.1-bin.zip /usr/local`
1. You need to add the following at the end of your `.profile` (assuming bash):
    `export ANT_HOME=/usr/local/apache-ant-1.10.1-bin.zip`
    `export PATH=$PATH:$ANT_HOME/bin`

In order to remove Ant, you just need to remove the two previous lines from your `.profile`, and remove the `/usr/local/apache-ant-1.10.1-bin` folder.

[ant]: http://ant.apache.org/bindownload.cgi
[currentant]: https://ant.apache.org/bindownload.cgi#Current%20Release%20of%20Ant

### Getting the TextMate to SublimeText/SublimeText to TextMate converters

Assuming you will be working in your `~/GitHub` folder (change accordingly):

1. Get a copy of the TextMate-to-Sublime-Converter scripts:
    `cd ~/GitHub`
    `git clone https://github.com/srbs/textmate-to-sublime-converter`

1. Delete the directory `Sublime Text` from the examples directory (we want to replace the example with the Sublime Text bundle that we want to convert):
    `rm -r textmate-to-sublime-converter/examples/subl2tm/Sublime\ Text/

1. Get a copy of the Sublime syntax package that you want to convert; our package of interest is:
    `git clone https://github.com/BorisChumichev/modelicaSublimeTextPackage`

1. Copy the Sublime syntax package to the `Sublime Text` directory that we erased:
    `cp -r modelicaSublimeTextPackage/ textmate-to-sublime-converter/examples/subl2tm/Sublime\ Text/`

1. Change to that directory:
    `cd textmate-to-sublime-converter/examples/subl2tm/`

1. We can now use ant to perform the relevant conversion:
    `ant -f build.xml`

1. Rename your new bundle, and move it to your `GitHub` directory:
    `mv Sublime\ Text ~/GitHub/Modelica.tmbundle`


### Posting the TextMate bundle in GitHub

Assuming you now have a TextMate bundle in `~/GitHub/Modelica.tmbundle`, you can follow these steps:

1. Create a git repository in the bundle:

    `cd ~/GitHub/Modelica.tmbundle`
    `git init`

1. Add all files to the repository:
    `git add .`

1. Do the first commit of the repository:
    `git commit -m 'Initial commit from conversion'`

1. In order to publish it to GitHub.com, the easiest way is to use [GitHub Desktop](https://desktop.github.com), open the repository in it (on the Mac, you can use `open -a GitHub\ Desktop ~/GitHub/Modelica.tmbundle`), and click "Publish".