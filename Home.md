Welcome to the smart-committer wiki!

## Quick start
You can download a binary from [Release](https://github.com/linmx0130/smart-committer/releases).
Then put the file in a local binary path. For example, on Linux,

```
$ tar xvf smart-committer-linux-x86_64.tar.gz
$ sudo mv scommit /usr/local/bin/scommit
```

Then initialize the configuration with the following commands. You may replace `vi` with the editor you love.
```
$ scommit --config
$ vi $HOME/.config/smart-committer/config.toml
```

If you want to try the latest version on the main branch, clone this repo and build with cargo:
```
$ git clone git@github.com:linmx0130/smart-committer.git
$ cd smart-committer && cargo build --release
$ sudo mv target/release/scommit /usr/local/bin/scommit
```