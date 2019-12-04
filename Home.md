Downloading and Compiling Classcoin from source code

Open up terminal and execute the following commands in order:
- `which brew || /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
- `brew install --force cmake boost llvm@8 openssl`
- `brew link --force llvm@8`
- `ln -s /usr/local/opt/llvm@8 /usr/local/opt/llvm`
- `export CC=/usr/local/opt/llvm@8/bin/clang`
- `export CXX=/usr/local/opt/llvm@8/bin/clang++`
- cd Desktop
- `git clone https://github.com/prismspecs/classcoin.git`
- `cd classcoin`
- `mkdir build`
- `cd build`
- `cmake ..`
- `make`

If you were following along in class, you may just want to resume the process of 'make'ing the software. This can be done by getting into the correct directory, in our case:
- Open terminal and type the following in order (hit enter after each command)
- `cd Desktop/classcoin/build
- `make`

At this point, after 10-30 minutes of compiling, the software will hopefully be ready to use. It will be inside a new directory called `src`, so you'll want to `cd` into that folder.
- `cd src`

Take a look around. You should see something like this:
![a view of the src folder after compiling the software](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-src-folder.png)
