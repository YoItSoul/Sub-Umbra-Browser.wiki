# Microsoft Defender flagged Umbra

New programs without a paid signing certificate are sometimes flagged by Defender's machine-learning
checks (detection names ending in `!ml`). Reporting it helps everyone who downloads Umbra after you.

**[Open Microsoft's report form](https://www.microsoft.com/wdsi/filesubmission)**

## From Umbra

Settings, About, **Antivirus flagged Umbra?** opens Microsoft's report form with the description,
"Incorrectly detected" and the definition version filled in, and a button that shows `Umbra.exe` in
Explorer for the upload. Add the detection name from Windows Security, Protection history.

## If Umbra can't run

1. Go to [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/wdsi/filesubmission) and sign in.
2. Choose **Home customer** and **Microsoft Defender Antivirus**, and upload `Umbra.exe`.
3. Choose **Incorrectly detected as malware/malicious**, and paste:

> Sub Umbra Browser (Umbra.exe) by Studio Black: a free, open-source (GPL-3.0) web browser for
> Windows built on Chromium. Source code and releases:
> https://github.com/YoItSoul/Sub-Umbra-Browser . Release builds are made from the public source
> by GitHub Actions. We believe this detection is a false positive and ask that it be reviewed.

## Why it happens

An unsigned program is judged by its traits, as Umbra was before 0.1.7. Umbra is built to look like
what it is: the exe carries full version details (company, description, copyright), a normal debug
directory naming only `Umbra.pdb` (no local paths), and no keyboard-polling import.

Defender has flagged test copies run from the Temp folder with a remote debugging port open, which is
what cookie-stealing malware does; the same exe scans clean, and Umbra itself refuses that port
outside its developer mode. Releases from 0.1.7 on are code-signed, which should make this rarer.
