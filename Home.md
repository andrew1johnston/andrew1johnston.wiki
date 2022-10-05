Welcome to the andrew1johnston wiki!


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
* [webhint](https://chrome.google.com/webstore/detail/webhint/gccemnpihkbgkdmoogenkbkckppadcag?hl=en)

## Accessibility tools

* [NVDA](https://www.nvaccess.org/)
* [JAWS](https://www.freedomscientific.com/)


## Developer Tools

* [Fiddler Everywhere](https://www.telerik.com/fiddler/fiddler-everywhere)

# Terminal configuration

* Bash: [Oh My Bash](https://ohmybash.nntoan.com)
* Zsh: [Oh my Zsh](https://ohmyz.sh)
* Windows: [Windows terminal + Oh My Posh](https://www.hanselman.com/blog/my-ultimate-powershell-prompt-with-oh-my-posh-and-the-windows-terminal)

# Development standards

## Git

### Commit messages

* ticket number + sentence in imperative mood starting with verb
* Verbs are: add, change, remove, fix, format, move, refactor, upgrade 
* e.g. Add content security policy, Change input component to be accessible, Remove dead code, Fix issue with user input in currency field, Upgrade package...
* use body to further explain 
* the history of your changes on a feature branch usually isn't relevant on main branch - squash the commit history and exclude irrelevant historical comments from body 

