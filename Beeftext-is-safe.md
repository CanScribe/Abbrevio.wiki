# Antivirus

Occasionally, Beeftext gets flagged by antivirus/security software as malicious software. For instance, on the day of the release of Beeftext 9.0, a scan of the installer on [virustotal.com](https://www.virustotal.com/gui/file/056f9464fbc12d7f27f65b3c4825b27cbad758ed4efc4f5e6f179845b4091688/detection) showed that 4 out of 64 tested AV engines flagged the file as malicious.

[[/assets/images/VirusTotal.png|alt=virustotal.com report]]

Do not worry, **Beeftext is safe**. The problem is linked to the way Beeftext operates. In order to properly detect keyword and trigger combo substitution, Beeftext *listens* to the keystrokes typed by the user. Unfortunately, this is exactly the same behavior as the one implemented by malicious keyloggers that record your keystrokes in order to intercept your usernames and passwords. As a consequence, security software (Antiviruses, Malware protection and web security software) that perform an advanced analysis of the behavior of applications (known as heuristic analysis) may mistakenly consider Beeftext as harmful. 

Beeftext does not store nor share what you type. As soon as we are sure you're not typing a keyword, Beeftext wipe your last typed characters from memory. Furthermore, Beeftext is open-source, so the entire [source code](https://github.com/xmichelo/Beeftext/) is accessible to anybody willing to verify its safety.