That dingdang "Library not loaded" thing from openssl:

```
brew uninstall openssl; brew uninstall openssl; brew install https://github.com/tebelorg/Tump/releases/download/v1.0.0/openssl.rb
```

If that doesn't work, it's because you are on a newer version of Homebrew that doesn't let you shove non-checksummed dependencies into your path. So instead of the above command you have to do:

```
brew install rbenv/tap/openssl@1.0
ln -sfn /usr/local/Cellar/openssl@1.0/1.0.2t /usr/local/opt/openssl
```

`