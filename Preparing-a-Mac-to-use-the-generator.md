> This document is a work in progress!

# 1. Install some applications

- [iTerm](http://iterm2.com/) – a slightly nicer alternative to the built-in Terminal app.
- A good text editor – either [Sublime Text](http://www.sublimetext.com/3) or [Atom](https://atom.io/)

# 2. Set up your dotfiles

Dotfiles are files in your home directory that begin with a dot, like `.bashrc` and `.gitconfig`. They configure various developer apps on your system.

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

You can go to `~/code/dotfiles` and re-run that command to resync them whenever you've edited the dotfiles.


# 3. Install Homebrew

This gives you the `brew` command, which is useful for installing lots of thingss.

Visit [brew.sh](http://brew.sh/) for installation instructions.

# 4. Install Node

1. `brew install node`

> Note: if you want to not have to use `sudo` when installing an NPM module globally, you'll need to TODO

2. Install [n](https://github.com/tj/n), a tool for switching between different versions of Node: `npm i --global n` (you might need `sudo`)
