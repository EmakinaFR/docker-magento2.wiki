`You don't have write permissions for the /Library/Ruby/Gems/2.3.0 directory.`

This is a common problem when using the default Ruby installation provided with macOS. The easiest solution is to install a new version via Homebrew and use it instead of the previous one.
```
brew install ruby 

echo 'export GEM_HOME="$HOME/.gem"' >> ~/.bash_profile
echo 'export PATH="/usr/local/opt/ruby/bin:$HOME/.gem/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

***
