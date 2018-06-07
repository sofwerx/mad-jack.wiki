__Issue 1:__ The daily pcap dumps became larger each day eventually filling the entire hard drive and causing the laptop to become unresponsive.

_Solution_

1. Forwarded pcap data to secondary internal laptop hard drive.

2. Added an external hard drive.

3. A curator container was added that expires all pcap data older than 7 days (therefore preventing the hard drives from becoming full.)
<hr>

__Issue 2:__ The bluerange0 laptop hard drive filled up from the pcap dump and would stop responding.

_Solution_

1. The docker container was programmed to use the secondary internal laptop hard drive.

2. An external hard drive was connected to the laptop.

3. Was installed and configured to purge indexes older than seven days. This will prevent the hard drives from filling up.
<hr>

__Issue 3:__ AP syslog does not log web interface logon attempts.

_Solution_

  Called the manufacturer (Arachnis) and they said that these events are not logged. They said that they will submit a request to potentially add this feature in the future.
<hr>

__Issue 4:__ Setinl Watcher menu options do not show in the Firefox browser.

_Solution_

Use the Chrome browser. All menu options will now show.
<hr>

__Issue 5:__ Received a "Headless Error" command failure when trying to run a watcher.

_Solution_ 

This can be resolved by installing the following:

1. Install "ss" command.

    a. Open a terminal window

    b. Type "sudo yum install –y iproute"

2. Install [PhantomJS](https://www.vultr.com/docs/how-to-install-phantomjs-on-ubuntu-16-04)
<hr>