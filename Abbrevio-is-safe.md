# Antivirus

Occasionally, Abbrevio gets flagged by antivirus/security solutions as malicious software. For instance, on the day of the release of Beeftext 9.0 (the original project Abbrevio is based on), a scan of the installer on [virustotal.com](https://www.virustotal.com/gui/file/056f9464fbc12d7f27f65b3c4825b27cbad758ed4efc4f5e6f179845b4091688/detection) showed that 4 out of 64 tested AV engines flagged the file as malicious.

> **Note:** this specific scan result is a historical example from the original Beeftext project. It has not been re-run against Abbrevio's own installer, so treat the 4/64 figure as illustrative rather than a current Abbrevio statistic.

[[/assets/images/VirusTotal.png|alt=virustotal.com report]]

Do not worry, **Abbrevio is safe**. The problem is linked to the way Abbrevio operates. In order to properly detect keywords and trigger combo substitution, Abbrevio *listens* to the keystrokes typed by the user. Unfortunately, this is exactly the same behavior as the one implemented in malicious keyloggers that record your keystrokes in order to intercept your usernames and passwords. As a consequence, security software (Antiviruses, Malware protection and web security software) that perform an advanced analysis of the behavior of applications (known as heuristic analysis) may mistakenly consider Abbrevio as harmful. 

Abbrevio does not store nor share what you type. As soon as we are sure you're not typing a keyword, Abbrevio wipe your last typed characters from memory. Furthermore, Abbrevio is open-source, so the entire [source code](https://github.com/CanScribe/Abbrevio/) is accessible to anybody willing to verify its safety.

# SmartScreen

If you have Windows Defender SmartScreen enabled in your Windows Security settings (it is on by default), you will most likely get a warning screen from Windows when you try to launch the Abbrevio installer.

[[/assets/images/SmartScreen1.png|alt=SmartScreen warning message]]

This screen basically tells you that Abbrevio might be dangerous, and that you should probably avoid installing it. Again, *it is safe to install Abbrevio*. You are getting this message because, in order to be accepted by the SmartScreen mechanism, Microsoft requires that your installer and application are [digitally signed](https://en.wikipedia.org/wiki/Digital_signature) using an [EV code signing certificate](https://en.wikipedia.org/wiki/Extended_Validation_Certificate), which costs roughly **$500 per year**. This is not an option, as Abbrevio development budget is zero, and the developer disagrees with the policy applied by Microsoft for SmartScreen validation.

You can bypass the SmartScreen window by following the `More info` link and clicking on the `Run anyway` button.

[[/assets/images/SmartScreen2.png|alt=SmartScreen warning message]]
