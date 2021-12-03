
Installation:
https://docs.flutter.dev/get-started/install

M1 Setup Notes. Rosetta 2 is installed here.
https://github.com/flutter/flutter/wiki/Developing-with-Flutter-on-Apple-Silicon

To get to bash_profile....open finder -> users/[user] and CMD-SHIFT-PERIOD (to show hidden files)

Add environment variable to .bash_profile. Add the following line, substituting your path to bin:
export PATH="$PATH:/[my-path-to-flutter-folder]/bin
Example:
export PATH="$PATH:/$HOME/developer/flutter 2/bin