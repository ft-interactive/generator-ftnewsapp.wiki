> This document is a work in progress!

# Install important apps

- XCode – install this from the App Store. Then open it once, to accept the terms and conditions.
- [iTerm](http://iterm2.com/) – a slightly nicer alternative to the built-in Terminal app.
- A good text editor – either [Sublime Text 3](http://www.sublimetext.com/3) or [Atom](https://atom.io/)
  - If you choose Sublime Text, also [install Package Control](https://packagecontrol.io/installation) into it, and use that to install any ST3 packages you want (Emmet etc.)

# Install Homebrew

This gives you the `brew` command, which is an OS X package manager. It's a popular way to install many development tools.

Visit [brew.sh](http://brew.sh/) for installation instructions (at the bottom).

You can run `brew doctor` to see if everything is OK, but don't panic if it complains about stuff; it's just a guide to help debug problems you might be having. If you're not having problems then don't worry.

# Set up your dotfiles

Dotfiles are files that live in the root of your home directory that begin with a dot, like `.bashrc` and `.gitconfig`. Setting them up nicely will make life in the terminal much easier.

The technique here involves having a dotfiles **repo** (useful because you can track changes with git) and periodically 'syncing' the files to your home directory (where they actually have an effect on your system).

1. Open iTerm and and run this to make hidden files visible on your system: `defaults write com.apple.finder AppleShowAllFiles YES`

2. Navigate to your code directory: `cd ~/code`
  - you can use any other directory if you want.
  - if it doesn't exist, you may need to create it first: `mkdir ~/code` (and then `cd` into it)

3. Clone this popular [dotfiles repo](https://github.com/mathiasbynens/dotfiles): `git clone https://github.com/mathiasbynens/dotfiles`

4. Open this folder in your editor.

5. Add a new file called `.extra` and put this in it (change the name and email address to your own):

```
# Configure git
GIT_AUTHOR_NAME="Joe Bloggs"
GIT_COMMITTER_NAME="$GIT_AUTHOR_NAME"
git config --global user.name "$GIT_AUTHOR_NAME"
GIT_AUTHOR_EMAIL="joe@bloggs.com"
GIT_COMMITTER_EMAIL="$GIT_AUTHOR_EMAIL"
git config --global user.email "$GIT_AUTHOR_EMAIL"
git config --global credential.helper osxkeychain
git config --global url."https://".insteadOf git://
```

Now run this command (make sure you're in `~/code/dotfiles` first) to sync them to your home directory:

```sh
$ ./bootstrap.sh
```

...then open a new terminal tab, and it should look more colourful.

Whenever you need to resync your dotfiles, just re-run that bootstrap script and then open a new terminal tab again.

### What you can now do

Your terminal **prompt** should be much more readable and useful, telling you things like your current directory (and git branch if applicable), so it's easier to avoid mistakes.

You also have many new shortcut commands, including:

- `mkd some-directory` – like doing `mkdir some-directory` and then `cd some-directory` in one go
- `o` – open the current directory in the Finder.
- `cdf` – change into whatever directory you've currently got open in the Finder
- `server` – launch a simple localhost server for the current directory, and open it in your browser.

Look in the `.functions` and `.aliases` files for more.

# Install Fasd

[Fasd](https://github.com/clvv/fasd) gets you the very useful `z` command (and some others that you probably won't use). `z` is like `cd` but with search capabilities. It knows which directories you use most often (and most recently) and guesses what you meant. For example, if you type `z coolproj` it might take you to `~/code/new-stuff/my-cool-project`.

1. First install it with brew: `brew install fasd`
2. Open your dotfiles (`s ~/code/dotfiles`), and add the following to your `.extra`:

```
# set up Fasd commands (z and zz)
fasd_cd() {
  if [ $# -le 1 ]; then
    fasd "$@"
  else
    local _fasd_ret="$(fasd -e 'printf %s' "$@")"
    [ -z "$_fasd_ret" ] && return
    [ -d "$_fasd_ret" ] && cd "$_fasd_ret" || printf %s\n "$_fasd_ret"
  fi
}
alias z='fasd_cd -d'
alias zz='fasd_cd -d -i'
```

Then resync your dotfiles (see above).


# Set up Node

First, if you haven't got Node (try `node -v`), just install any old version of Node using brew (`brew install node`) or downloaded from [website](http://nodejs.org/). (This is just so we can get the `npm` command.)

2. Install [n](https://github.com/tj/n), a tool for switching between different versions of Node: `npm i --global n` (you might need `sudo`)

3. Use `n` to install a few versions of Node (e.g. `n 0.10 && n 0.11.13 && n 0.12`)

4. Globally install some Node modules that we use in IG (you might need to add sudo): `npm install --global gulp grunt-cli yo bower generator-ftnewsapp`

# Set up Ruby and Sass

## Install rvm (optional)

> If you're happy with the old version of Ruby that comes with OS X (try `ruby -v`), then you can skip this step.

1. Install [rvm](https://rvm.io/)
2. Check: the rvm installer might have added something to your `.bash_profile` or your `.bashrc` (in your home directory). If so, this will get overwritten next time you resync your dotfiles. So copy the relevant line(s) over to the original file in `~/code/dotfiles`, then resync them.
3. Use rvm to install the latest stable Ruby.

## Install Sass

Just do `gem install sass`. (You might need `sudo` if you're not using Ruby via rvm.)
