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