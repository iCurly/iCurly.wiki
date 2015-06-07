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

### Reduced dependencies:
- not requiring to install bash
- not requiring to install java 
- not requiring to install python 
- use ssh to control your download manager