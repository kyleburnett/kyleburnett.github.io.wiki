# Step 1: Download Prerequisites

Jekyll requires Ruby and Ruby Gems. Mac comes with a ruby version but the operating system will prevent some gems from being installed for that version. To get around this, use `rbenv` to install independent versions of Ruby.

1. Install using homebrew.
   ```
   $ brew install rbenv
   ```
2. Run `rbenv init` and follow the instructions to set up `rbenv` integration with your shell.
3. Close and reopen the terminal window.
4. Run the following script to check that `rbenv` was installed correctly.
   ```
   $ curl -fsSL https://github.com/rbenv/rbenv-installer/raw/master/bin/rbenv-doctor | bash
   ```

# Step 2: Install Ruby Version

Navigate to the project directory, install the most recent, stable version of Ruby.

```
$ rbenv local 2.5.0
```

A file called `.ruby-version` will be added to the current directory. Add this to the project's `.gitignore` file.