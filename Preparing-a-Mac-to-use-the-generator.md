> This document is a work in progress!

# Install important apps

- [iTerm](http://iterm2.com/) – a slightly nicer alternative to the built-in Terminal app.
- A good text editor – either [Sublime Text](http://www.sublimetext.com/3) or [Atom](https://atom.io/)

# Set up your dotfiles

Dotfiles are files in your home directory that begin with a dot, like `.bashrc` and `.gitconfig`. Setting them up properly will make your life a lot easier.

1. Open iTerm and navigate to your code directory: `cd ~/code`
  - you can use any other directory if you want.
  - if it doesn't exist, you may need to create it first: `mkdir ~/code` (and then `cd` into it)

2. Clone this popular [dotfiles repo](https://github.com/mathiasbynens/dotfiles): `git clone https://github.com/mathiasbynens/dotfiles`

3. Open this folder in your editor.

4. Add a new file called `.extra` and put this in it (change the name and email address to your own):

```
# Configure git
GIT_AUTHOR_NAME="Joe Bloggs"
GIT_COMMITTER_NAME="$GIT_AUTHOR_NAME"
git config --global user.name "$GIT_AUTHOR_NAME"
GIT_AUTHOR_EMAIL="joe@bloggs.com"
GIT_COMMITTER_EMAIL="$GIT_AUTHOR_EMAIL"
git config --global user.email "$GIT_AUTHOR_EMAIL"
git config --global credential.helper osxkeychain
```

Now run this command (make sure you're in `~/code/dotfiles` first) to sync them to your home directory:

```sh
$ ./bootstrap.sh
```

Whenever you need to resync your dotfiles, just re-run that bootstrap script.

# Install Homebrew

This gives you the `brew` command, which is useful for installing lots of things.

Visit [brew.sh](http://brew.sh/) for installation instructions.

Run `brew doctor` after installing to see if everything is OK. Don't panic if it complains about stuff.

# Install Fasd

[Fasd](https://github.com/clvv/fasd) gets you the very useful `z` command (and some others).

1. First install it with brew: `brew install fasd`
2. Open your dotfiles (`s ~/code/dotfiles`), and add `eval "$(fasd --init auto)"` to your `.bash_profile`.
3. Resync your dotfiles (see above).

# Install Node

First install a basic Node from brew, to `brew install node`

> Note: if you want to not have to use `sudo` when installing an NPM module globally, you'll need to TODO

2. Install [n](https://github.com/tj/n), a tool for switching between different versions of Node: `npm i --global n` (you might need `sudo`)

# Set up Ruby stuff

## Install rvm

If you're happy with the old version of Ruby that comes with OS X (try `ruby -v`), then you can skip installing rvm.

1. Install [rvm](https://rvm.io/)
2. Check: the rvm installer might have added something to your `.bash_profile` or your `.bashrc` (in your home directory). If so, this will get overwritten next time you resync your dotfiles. So copy the relevant line(s) over to the original file in `~/code/dotfiles`, then resync them.
3. Use rvm to install the latest stable Ruby.

## Install Sass

Just do `gem install sass`. (You might need `sudo` if you're not using Ruby via rvm.)