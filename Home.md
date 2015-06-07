### What is iCurly and what can it do?
The "iCurly" (sh/shell) script collection can download files from one click hosters (OCH)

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
- "grep": regex filter
- "tr": pattern replacing
- "curl": download the launch page / sending post requests / downloading the file

### Why was iCurly written?
- curiosity
- gotten sick/annoyed/angry over the monopoly that Jdownloader has with its addware ladden installer and hideous promotion tactics

### What can you do to contribute?
- I take **no** money!
- I accept source code / the scripts are quite self explanatory and commented on certain steps

### Security
- A word of caution: a shell script can do anything to your computer like any other program does
- You can check the source code yourself. Even as a non programmer its small and I try to comment it well enough
- don't run these shell scripts as root!
- **keep curl up to date**: Curl is dependent on libraries like OpenSSL if that certain OpenSSL version had a vulnerability curl will inherit that and be exploitable. Curl itself does processing of data from the web and could also be exploited.

### Reduced dependencies:
- not requiring to install bash
- not requiring to install java 
- not requiring to install python 
- use ssh to control your download manager