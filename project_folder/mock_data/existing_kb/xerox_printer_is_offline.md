Here is a clean Markdown KB document based on your matching issues:

---

# Knowledge Base

---

## Issue: Xerox printer is offline

### Description
The main printer on floor 2 is showing an offline status error code.

### Resolution
1.  **Check Physical Connections:**
    *   Verify the printer is powered on.
    *   Ensure the network cable is securely connected to both the printer and the wall/switch port.
2.  **Restart the Printer:**
    *   Turn off the printer using its power button.
    *   Wait 10-15 seconds.
    *   Turn the printer back on.
3.  **Clear Print Queue (on your computer):**
    *   Go to `Control Panel` > `Devices and Printers` (Windows) or `System Settings` > `Printers & Scanners` (macOS).
    *   Right-click the Xerox printer and select `See what's printing` or `Open Print Queue`.
    *   Cancel any pending print jobs.
4.  **Verify Network Connectivity:**
    *   If you know the printer's IP address, open Command Prompt (Windows) or Terminal (macOS) and type `ping [printer_ip_address]`. A successful ping indicates network connectivity.
    *   If the ping fails, contact IT support to check network infrastructure.
5.  **Check Printer Status from Server (if applicable):**
    *   If the printer is managed by a print server, an administrator should check the server's print management console for printer status and errors.
6.  **Re-add Printer (as a last resort):**
    *   Remove the existing printer from your computer's `Devices and Printers`.
    *   Add the printer again, either by searching for it or by entering its IP address.

---

## Issue: Paper jam in tray 2

### Description
Every time I try to print double-sided pages, the paper jams up in tray 2.

### Resolution
1.  **Clear Existing Jam:**
    *   Carefully open all access panels on the printer, following the printer's instructions to locate and remove all jammed paper fragments. Be gentle to avoid tearing the paper inside the mechanism.
    *   Close all panels securely.
2.  **Inspect Paper Quality and Type:**
    *   Ensure you are using paper that is within the printer's specifications for thickness and type, especially for duplex (double-sided) printing.
    *   Avoid using wrinkled, damaged, or heavily textured paper, as these are prone to jamming.
3.  **Check Paper Loading in Tray 2:**
    *   Remove the paper from Tray 2.
    *   Fan the stack of paper to separate sheets and remove any static.
    *   Reload the paper into Tray 2, ensuring it is neatly stacked, aligned with the guides, and not overfilled beyond the maximum fill line.
    *   Make sure the paper guides are snug against the edges of the paper without being too tight.
4.  **Clean Feed Rollers (if accessible):**
    *   Consult your printer's manual for instructions on how to access and clean the paper feed rollers for Tray 2. Dust and paper residue can accumulate on rollers, reducing their grip and causing jams. Use a lint-free cloth lightly dampened with water or isopropyl alcohol.
5.  **Update Printer Firmware/Drivers:**
    *   Visit the printer manufacturer's website (e.g., Xerox support) and check if there are any available firmware or driver updates for your specific printer model. Sometimes updates include fixes for paper handling issues.
6.  **Try Different Paper:**
    *   Test printing duplex with a fresh ream of known good quality paper to rule out issues with your current paper supply.

---

## Issue: HP printer not found

### Description
I cannot discover the new network printer from my desktop computer.

### Resolution
1.  **Verify Printer Power and Network Connection:**
    *   Ensure the HP printer is powered on.
    *   Check that the network cable is securely plugged into the printer's Ethernet port and into a live network jack or switch port. For wireless printers, ensure it's connected to the correct Wi-Fi network.
2.  **Obtain Printer's IP Address:**
    *   Print a network configuration page directly from the printer's control panel. This page typically lists the printer's IP address. (Refer to your HP printer manual for exact steps, usually found in network settings).
3.  **Test Network Connectivity (from your desktop):**
    *   Open Command Prompt (Windows) or Terminal (macOS).
    *   Type `ping [printer_ip_address]` (replace `[printer_ip_address]` with the IP you obtained).
    *   If the ping is successful, your computer can communicate with the printer on the network. If it fails, there's a network issue preventing discovery (e.g., wrong subnet, firewall, or cabling).
4.  **Add Printer Manually by IP Address:**
    *   **Windows:**
        *   Go to `Control Panel` > `Devices and Printers` > `Add a printer`.
        *   Select `The printer that I want isn't listed`.
        *   Choose `Add a printer using a TCP/IP address or hostname`.
        *   Select `TCP/IP Device` for the device type.
        *   Enter the printer's IP address in the `Hostname or IP address` field.
        *   Follow the prompts to select the appropriate HP driver.
    *   **macOS:**
        *   Go to `System Settings` > `Printers & Scanners`.
        *   Click the `+` button.
        *   Click the `IP` tab.
        *   Enter the printer's IP address in the `Address` field.
        *   Choose `HP Jetdirect - Socket` for the Protocol.
        *   Select the appropriate HP driver from the `Use` dropdown.
5.  **Check Firewall Settings (on your desktop):**
    *   Temporarily disable your computer's firewall (Windows Defender Firewall, third-party firewall) to see if it's blocking printer discovery. If it works, re-enable the firewall and add an exception for printer discovery protocols (e.g., port 161/SNMP, 5353/mDNS).
6.  **Install Printer Drivers:**
    *   Even if discovery fails, you might need to download and install the latest drivers directly from the HP support website for your specific printer model. This often includes utilities that can help with network setup.
7.  **Consult IT Support:**
    *   If you've followed these steps and still cannot discover or connect to the printer, contact your IT support team. There might be specific network configurations (VLANs, network segmentation) or print server settings preventing discovery.

---