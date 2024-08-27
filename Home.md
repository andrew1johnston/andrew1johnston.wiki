# Front end developer set up

## Visual Code extensions

From a command window, run the following
```
code --install-extension dbaeumer.vscode-eslint
code --install-extension streetsidesoftware.code-spell-checker
code --install-extension esbenp.prettier-vscode
code --install-extension wayou.vscode-todo-highlight
code --install-extension eamodio.gitlens
code --install-extension paulmolluzzo.convert-css-in-js
code --install-extension mikestead.dotenv
code --install-extension ritwickdey.LiveServer
code --list-extensions
```

## Chrome extensions

React
* [React DevTools](https://github.com/facebook/react-devtools) 
* [Redux DevTools](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=en)  

Angular
* [Angular DevTools](https://chrome.google.com/webstore/detail/angular-devtools/ienfalfjdbdpebioblfackkekamfmbnh?hl=en)

Security
* [CSP Evaluator](https://chrome.google.com/webstore/detail/csp-evaluator/fjohamlofnakbnbfjkohkbdigoodcejf/related?hl=en)

Accessibility
* [WAVE Evaluation Tool](https://chrome.google.com/webstore/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh?hl=en-US)   
* [axe DevTools](https://chrome.google.com/webstore/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd)
* [Taba11y](https://chrome.google.com/webstore/detail/taba11y/aocppmckdocdjkphmofnklcjhdidgmga?hl=en)

Misc
* [webhint](https://chrome.google.com/webstore/detail/webhint/gccemnpihkbgkdmoogenkbkckppadcag?hl=en) - includes cross browser compatibility check
* [locale switcher](https://chrome.google.com/webstore/detail/locale-switcher/kngfjpghaokedippaapkfihdlmmlafcc)
* [Dimensions](https://chrome.google.com/webstore/detail/dimensions/baocaagndhipibgklemoalmkljaimfdj/related?hl=en)
* [Source Map Explorer](https://www.npmjs.com/package/source-map-explorer)

## Accessibility tools

* [NVDA](https://www.nvaccess.org/)
* [JAWS](https://www.freedomscientific.com/)
* [Colour Contrast Analyser](https://www.tpgi.com/color-contrast-checker)


## Developer Tools

* [Fiddler Everywhere](https://www.telerik.com/fiddler/fiddler-everywhere)

### Performance
* [webpack-bundle-analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)
* [source-map-explorer](https://www.npmjs.com/package/source-map-explorer)

# Terminal configuration

* Bash: [Oh My Bash](https://ohmybash.nntoan.com)
* Zsh: [Oh my Zsh](https://ohmyz.sh)
* Windows: [Windows terminal + Oh My Posh](https://www.hanselman.com/blog/my-ultimate-powershell-prompt-with-oh-my-posh-and-the-windows-terminal)


## Git config

```shell
# create git aliases
git config --global alias.pushf   'push --force-with-lease'
git config --global alias.logp    'log --pretty="%h   %cn   %s"'
git config --global alias.last    'log -1 HEAD --stat'
git config --global alias.cherryp 'cherry-pick --no-commit'
git config --global alias.logpd   'log --pretty=format:"%h %ad %s" --date=format:"%Y-%m-%d"'

# list all aliases
git config --get-regexp alias
```