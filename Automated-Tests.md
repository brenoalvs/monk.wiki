## Acceptance Tests
Here you will learn how to configure and run our acceptance tests.

#### The Workspace
For these tests you will need:
+ The iMacros Browser Automation Tool. You can download it for your browser:
[Google Chrome](https://chrome.google.com/webstore/detail/imacros-for-chrome/cplklnmnlbnpmjogncfgfijoopmnlemp)
[Mozilla Firefox](https://addons.mozilla.org/pt-BR/firefox/addon/imacros-for-firefox/)
+ And the extension that lets you open and save test files. Download it for your OS:
[Linux:](http://download.imacros.net/archive/iMacros-Cr/imacros_fio.tar.gz)
[Mac:](http://download.imacros.net/archive/iMacros-Cr/iMacros-for-Chrome-File-Access-Setup-Mac.dmg)
[Windows:](http://download.imacros.net/archive/iMacros-Cr/iMacros-for-Chrome-File-Access-Setup-Win.exe).

Once you have everything up and running, you can change the settings. Open the iMacros Tool, then click on **Manage > Settings**. Under **Recorder settings** check _Use CSS selectors_ and under **Path Settings** change your _Macros directory path_: to use the Monk tests directory at **_your WordPress path_/wp-content/plugins/monk/tests/acceptante/**.
And that's it! Now, please restart your browser to initiate the tests.

#### The Tests
Open your WordPress and then open the iMacros Tool. Now you will see all acceptance tests, click on the first one and **Play tab > Play Macro**. Please don't forget to follow the tests order. Have fun!