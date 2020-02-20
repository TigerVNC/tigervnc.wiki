## Private network
Before installing TigerVNC server, check you are on a private network at home (not a public network). Then check that your computer knows that you are on a private network (steps below). 
 1. In the task bar (bottom right), right click on the Network icon and choose **Open Network & Internet settings**
 2. If it says "Private network" under your connection, skip to "Install and setup TigerVNC server." If it says "Public Network" continue.
 3. Choose **Change connection properties**
 4. Choose **Private**
 5. Close settings. 

## Install and setup TigerVNC server
 1. Download and install TigerVNC server using the default settings. (As of Feb 2020 you need to download and install the nightly build from http://tigervnc.bphinz.com/nightly/ )
 2. Restart your computer.
 3. In the task bar (bottom right), choose the up arrow to show more task icons, then right click on the TigerVNC icon and choose **Options**
 4. Under Authentication choose **Configure** and type a password.
 5. Choose **OK** to close the password window and **OK** to close the Server Properties window. 

## Firewall setup
The following instructions are for Windows built-in firewall. Adapt if you are using a 3rd-party firewall.
 1. From the **Start menu** type and choose **Firewall and network protection**
 2. Choose **Allow an app through firewall**
 3. Choose **Change settings**
 4. Choose **Add an app**
 5. Choose **Browse...**
 6. Browse to `C:\Program Files\TigerVNC\winvnc4.exe`
 7. Choose **Add**
 8. Choose **OK**
 
## Connecting
 1. Open the TigerVNC viewer on another computer (we'll call this the "remote (client) computer")
 2. Type in the name or IP address of the computer you want to connect to, then choose **Connect**
 3. Type in the password you setup for the server. Then choose **OK**

## Troubleshooting
If you get a "Can't establish connection" error. Here are a few steps to try to locate the problem. 

 1. Open TigerVNC's viewer on the same computer and connect to "localhost". This checks the VNC server is working on your computer. If you get the same error, check the following:
    * Review the "Install and setup TigerVNC server" section above.
    * If you have VNC software besides TigerVNC running, close or uninstall it.
 2. Open TigerVNC's viewer on the same computer and connect to your IP address on the network. This checks the firewall on the server computer is not an issue. If you get the same error on this step, review the "Firewall setup" section above. 
 4. On the remote computer enter the IP address/computer name. Using TigerVNC's viewer on the remote computer is recommended. If you use another viewer, here's some setting to check:
    * Protocol: **VNC** (Virtual Network Computing)
    * Server: (name/IP address of computer on your local network)
    * Username: (leave blank)
    * Password: (password you set up on the server, or leave blank if you want it to ask you every time).

## Making the connection secure
### What is a X.509 certificate?
Certificates allow three important security functions.
 * Certificates prove your identity.
 * Certificates prove the identity of the computer you are viewing (the one with the TigerVNC server).
 * Certificates keep private the contents of the communication between you and the remote computer. 

"X.509" is a standard type of certificate commonly used for websites. However, they are also useful for securing TigerVNC.

### Create a certificate
Unfortunately TigerVNC doesn't understand [Windows-style certificates](https://docs.microsoft.com/en-us/powershell/module/pkiclient/new-selfsignedcertificate?view=win10-ps) saved in the Windows certificate store or that end with the file extension `.pfx`. However, you can download OpenSSL to do the job. 

On the computer with the TigerVNC server:
 1. Find out the local IP address of the computer running the TigerVNC server. See [LifeHacker's instructions](https://lifehacker.com/how-to-find-your-local-and-external-ip-address-5833108) or depending on your browser [this webpage may be able to tell you](https://www.whatismybrowser.com/detect/what-is-my-local-ip-address).
 2. Visit https://bintray.com/vszakats/generic/openssl (Of the binaries [suggested by OpenSSL](https://wiki.openssl.org/index.php/Binaries), this is the simplest to run.)
 3. Choose the latest .zip download that matches your computer system (probably the one ending "win64-mingw.zip") 
 4. Uncompress the zip file.
 5. Go to the uncompress folder and double click **openssl.exe**.
 6. If you have Windows Defender SmartScreen, you may have to choose **More info** > **Run anyway**.
 7. Type the following (replace both instances of "192.168.1.5" with the local IP address you found in step 1 above)
    `req -x509 -newkey rsa -days 365 -nodes -config openssl.cnf -keyout vnc-server-private.pem -out vnc-server.pem -subj '/CN=192.168.1.5' -addext "subjectAltName=IP:192.168.1.5"`

Note: The private key should remain private to your computer. If you have syncing services (such as OneDrive, Dropbox, etc.), consider moving "vnc-server-private.pem" to a location that isn't synced or backed up. If you ever loose the private key, just create a new certificate and private key. The certificate you created expires in 365 days, so a year from now, you'll need to create a new certificate.

### Use the certificate with TigerVNC
On the computer with TigerVNC server:
 1. Right click the TigerVNC icon in the system tray (bottom right). 
 2. Choose **Options**
 3. Under "Session encryption" choose **TLS with X.509 certificates**
 4. Choose **Load X.509 Certificate**. Browse to the public key file you saved above ("vnc-server.pem").
 5. Choose **Load X.509 Certificate key**. Browse to the private key file you saved above ("vnc-server-private.pem"). 
 6. Choose **Apply**
 7. Copy the public key file ("vnc-server.pem") to your remote computer. Save it in the same folder as the TigerVNC viewer. This avoids some problems with the TigerVNC viewer on Windows. 

On the remote (client) computer: 
 1. Open the TigerVNC viewer
 2. Type in the name or IP address of the computer you want to connect to.
 3. Choose **Options...**
 4. Choose the **Security** tab
 5. Under **Path to X509 CA certificate** type the name of the your public key file you just copied (e.g. "vnc-server.pem"). If you are on Windows, this file needs to be located in the same folder as the viewer. Note: If you really want it in a different folder, you can use Linux-style path names, except the path name can't include spaces (and quotes around the path name don't work either).
 6. Type the password and choose **OK**
 7. On the computer with TigerVNC server you may have to choose **Accept** within 10 seconds. You can change this setting if needed.
 
### Why not use an external Certificate Authority (like Let's Encrypt)?
External Certificate Authorities issue certificates for public domain names but not local network IP addresses.