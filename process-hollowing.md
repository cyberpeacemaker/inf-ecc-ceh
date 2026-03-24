To see if a process like `SecurityHealthSystray.exe` (or any other system binary) has been "hollowed out" or replaced by a malicious payload, **Process Explorer** (part of the Microsoft Sysinternals suite) is the gold standard tool for ethical hackers and sysadmins.

Here is how you would use it to verify the integrity of your system processes:

### 1\. The "Verify" Function

Process Explorer can automatically check the digital signatures of all running processes against Microsoft’s trusted root certificates.

  * **How to do it:** Go to **Options** \> **Verify Image Signatures**.
  * **What to look for:** A new column will appear. Legitimate Windows files will say **"(Verified) Microsoft Windows"**. If a process says "No signature was present in the subject" or "Unable to verify," it is a major red flag.

-----

### 2\. VirusTotal Integration

This is perhaps the most powerful feature for a quick security audit. You can send the "hashes" of all your running processes to VirusTotal to see if any antivirus engines recognize them as malware.

  * **How to do it:** Go to **Options** \> **https://www.google.com/search?q=VirusTotal.com** \> **Check https://www.google.com/search?q=VirusTotal.com**.
  * **What to look for:** You’ll see a column showing results like `0/76`. If you see `15/76` in red, it means 15 different antivirus engines have flagged that specific file as malicious.

-----

### 3\. Detecting "Process Hollowing"

Process hollowing is a technique where an attacker starts a legitimate process (like `svchost.exe` or `SecurityHealthSystray.exe`) in a suspended state, unmaps the legitimate code, and replaces it with malicious code.

To spot this in Process Explorer, look for **Image/Memory Mismatches**:

1.  Right-click a suspicious process and select **Properties**.
2.  Compare the **Image** tab (what is on the disk) with the **Strings** tab (what is currently in memory).
3.  Click the **Strings** radio button for **Memory**. If the text in memory looks completely different from the text on the disk (e.g., you see IP addresses, URLs, or "PowerShell" commands in the memory of a calculator app), the process has likely been hollowed out.

-----

### 4\. Searching for "Mutants" and Handles

Malware often creates a "Mutex" (or Mutant) to ensure only one instance of itself is running.

  * **How to do it:** Press `Ctrl + L` to show the lower pane, then `Ctrl + H` to show Handles.
  * **What to look for:** Look for unusual handle names or file handles pointing to temporary directories (`AppData\Local\Temp`) that a system process shouldn't normally be touching.

### Summary Checklist for a Clean Process

| Indicator | Healthy Process | Suspicious Process |
| :--- | :--- | :--- |
| **Path** | `C:\Windows\System32` | `C:\Users\Name\Downloads` |
| **User** | `SYSTEM` or `LocalService` | `The current logged-in user` |
| **Verify** | `(Verified) Microsoft Windows` | `No signature / Unknown` |
| **VirusTotal** | `0 / 75` | `Anything > 0` |

Would you like me to provide a link to the **Sysinternals Suite** so you can download these tools directly from Microsoft?