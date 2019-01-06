
Create a Ubuntu 16.04 Single Processor with 10 GB Hard Drive and 2 GB of RAM

Make sure ports are open on shh, 37001, 37002 and write down the outside IP of your VPS.  If you plan on doing this from home, make sure you forward the ports on your router properly.

SSH to the box

`sudo add-apt-repository ppa:bitcoin/bitcoin`

[enter] to add it

`sudo apt-get update`

`sudo apt-get install git zip unzip -y`

`sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev libboost-all-dev software-properties-common libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libzmq3-dev software-properties-common -y`

`git clone git://github.com/TrustPlus/TRUSTplusXTP`

`cd TRUSTplusXTP`

** Remove “sudo” if you can **./

`sudo ./autogen.sh`

`sudo ./configure`

`sudo make`

Take a coffee break

`cd src`

`screen -R`

`./trustplusd -printtoconsole`

Press: Control+A Control+D

`./trustplus-cli getnewaddress “mn1”`

** Copy Down Address for your notes **

`./trustplus-cli dumpprivkey <theNewAddressYouJustMade>`

** Copy Down Privkey for your notes, treat this as a secret **

Send 100,000 XTP to <theNewAddressYouJustMade>

`./trustplus-cli masternode genkey mn1`

** Copy Down the MasternodeKeys in your notes, ignore the quotes **

** Check to see if the 100,000 has confirmed 6 times **

`./trustplus-cli getbalance`

** Once balance is at 100,000 XTP **

`./trustplus-cli masternode outputs`

** Copy Down Output. It is the Transaction ID of the 100,000 you just sent. Ignore the quotes"

Congratulations, you now have all the information you need to create the *.conf files.

For Ubuntu only !

`sudo pico ~/.trustpluscore/trustplus.conf`

Paste this below:

`rpcuser=trustplusrpc`

`rpcpassword=ChangeMe`

`rpcallowip=127.0.0.1`

`onlynet=ipv4`

`listen=1`

`server=1`

`daemon=1`

`maxconnections=64`

`externalip=`

`masternode=1`

`masternodeprivkey=`

Change your Password, enter the ExternalIP address and enter MasternodePrivKey you just made.

Press: Control+X then y

[enter]

`sudo pico ~/.trustpluscore/masternode.conf`

Enter your settings on the bottom line in this format:
 
mn1 <yourExternalIP>:37002 <your MasternodePrivKey> <your Transaction ID of the 100,000 XTP> 1

Press: Control+X then y

[enter]

Reboot!!

`sudo shutdown -r now`

When it comes back up.

`screen -R`

`./TRUSTplusXTP/src/trustplusd -printtoconsole`

Congratulations you did it.

Press: Control+A Control+D

`./TRUSTplusXTP/src/trustplus-cli masternode status`

If you see a message like this:

"status": "Masternode input must have at least 15 confirmations"

You are in great shape.







