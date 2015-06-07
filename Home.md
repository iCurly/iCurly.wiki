### Tag words: Jdownloader, replacement, och, javaless, pyLoad, one click hoster

### What is iCurly and what can it do?
The "iCurly" (sh/shell) script collection can download files from one click hosters (OCH)

(inspired by the deprecated pyLoad)

### What is iCurly not and what can't it do?
- till now only few OCHs are supported
- till now only freeloading is supported
- till now no captcha support

### What is required to run iCurly?
- internet connection
- runs on your SomethingPI with Linux and FreeBSD/arm
- only one additional tool(curl) + your basic Raspbian or FreeBSD(base) distro

### Tools used within the scripts
- "sed": stream editor
- "grep": regex filtering
- "tr": pattern/character replacing
- "curl": download the launch page / sending post requests / downloading the file

### Why was iCurly written?
- curiosity
- gotten addicted after the first script
- gotten sick/annoyed/angry over the monopoly that Jdownloader has with its Addware ladden installer and hideous promotion tactics

### Why was iCurly written in sh/shell?
- till now we don't need to understand DOM but DOM can also be handled in the shell
- well working regex tools
- it's the simplest way to get a basic working model
- the implementation was extremely rapid and easy (20 minutes to get the first simple script running)
- These shell scripts are dead simple you don't need to crawl through much code to understand how they work.
- another downloader module can be implemented in approx. 3 minutes
- no recompilation needed / write and test
- code fragments for similar tasks can be copied around (I will work on the possibility to get them pressed into many small functions that can be used like lego bricks)

### What can you do to contribute?
- I take **no** money!
- I accept source code / the scripts are quite self explanatory and commented on certain steps
- there is are templates

### Security
- A word of caution: a shell script can do anything to your computer like any other program does.
- Don't run these shell scripts as root!
- You can check the source code yourself. Even as a non programmer its small and I try to comment it well enough
- **keep curl up to date**: curl is dependent on libraries like OpenSSL if that certain OpenSSL version that  was compiled into curl (yeah! static linking not compiling) had a vulnerability curl will inherit that and be exploitable. Curl itself does processing of data from the web and could also be exploited.
- please keep in mind that we do text processing and that there was "shell shock"

### Reduced dependencies:
- not requiring to install bash
- not requiring to install java 
- not requiring to install python 
- use ssh to control your download manager