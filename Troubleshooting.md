`You don't have write permissions for the /Library/Ruby/Gems/2.3.0 directory.`

This is a common problem when using the default Ruby installation provided with macOS. The easiest solution is to install a new version via Homebrew and use it instead of the previous one.
```
brew install ruby 

echo 'export PATH="/usr/local/opt/ruby/bin:/usr/local/lib/ruby/gems/2.6.0/bin:$PATH"' >> ~/.bash_profile
source ~/.bash_profile
```

***
