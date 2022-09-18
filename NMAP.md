Syntax:
* sudo nmap (flags here) x.x.x.x (port specification)

This will scan for open ports, without port flag it just scans all ports

FLAGS:
* -sV = Enables version detection, will try to guess the service on the open ports by matching the data against an nmap database on common services. Usually accurate but don't bank on it!
* -A = Aggressive scan enables OS detection (-o), version detection (-sV), script scanning (-sC), and traceroute (--traceroute). This command provides a lot of valuable host info, but the increased amount of probes will most likely get it detected. 
* -o = Os detection tries to guess the OS of a machine scanned. Make sure not to rely on these commands as absolutes unless they are proven as absolutes. "After performing dozens of tests such as TCP ISN sampling, TCP options support and ordering, IP ID sampling, and the initial window size check, Nmap compares the results to its nmap-os-db database of more than 2,600 known OS fingerprints and prints out the OS details if there is a match. " (nmap website)
* -sC = script scan runs, which if no scripts specified yields the most common scripts. DANGEROUS TO USE BE CAREFUL< MAKE SURE YOU KNOW WHAT EVERY COMMAND DOES BEFORE RUNNING IT. "Nmap contains scripts for brute forcing dozens of protocols, including http-brute , oracle-brute , snmp-brute , etc. These scripts are the default set and are run when using the -sC or -A options rather than listing scripts with --script ." (nmap website)
* --traceroute = simply adds traceroute. 
* -p = specifies ports, use at the end like so: nmap -A x.x.x.x -p x-x