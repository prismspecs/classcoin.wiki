# Downloading and Compiling Classcoin from source code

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

At this point, after 10-30 minutes of compiling, the software will hopefully be ready to use. It will be inside a new directory called `src`, so you'll want to `cd` into that folder and then list the contents.
- `cd src`
- `ls`

Take a look around. You should see something like this:
![a view of the src folder after compiling the software](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-src-folder.png)

At this point you can start running the software.

# Creating a wallet
From inside the `src` folder, enter the following command:
- `./classwallet`

You'll be given a series of options. You want to follow the on screen prompts to create a new wallet.

![a view of the wallet software](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-wallet1.png)
![a view of the wallet software](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-wallet2.png)

Copy your information down to a text file!!! If you lose it, you will not be able to recover your Classcoins. Notice that you will get errors if you are not running the daemon, this is fine for now.

# Syncing the network
You will be running a "full node" which means you will be producing and sharing a full copy of the Classcoin ledger. Running a full node is different than mining. You need to run the the node in order to access and update your Classcoins, as well as to mine them. In order to run a node:
- exit the wallet if you have not already
- Still in Terminal, execute the following:
- `./ClassCoind`

![a view of starting the Classcoin daemon](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-classcoind.png)

This will have to be left running in the background while you mine, and when you look for your updated wallet information to check on your mining rewards.

# Mining Classcoin

Since ClassCoind must run in the background while you mine, you will need to open up a new Terminal window, which is best done from the File drop down menu.

- In terminal, make your way back to the correct folder (if it doesn't put you there automatically) by executing the following commands:
- `cd ~`
- `cd Desktop/classcoin/build/src`

Now run the mining software:
- `./classminer`
- It will ask you which address you want the rewards sent to, paste YOUR wallet address from before

You should see something like this

![a view of the mining software](https://github.com/prismspecs/classcoin/raw/master/documentation/ss-miner1.png)

You are successfully mining!

# Checking your balance

After mining for a while (give it at least 30 minutes) you can check your balance by doing the following in Terminal from within the `src` folder

- `./classwallet --scan-coinbase-transactions`
- Enter your wallet name and password, then check your balance at the prompt. Hopefully you will have some coin!