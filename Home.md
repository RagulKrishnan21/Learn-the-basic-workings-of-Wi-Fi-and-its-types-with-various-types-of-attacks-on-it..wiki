
## The basic working of Wi-Fi:

WiFi operates by transmitting data via radio waves, with devices communicating through the exchange of radio signals within the network. Access Points (APs) serve as pivotal hubs, receiving and transmitting data between connected devices.

WiFi networks are distinguished by their Service Set IDentifier (SSID), essentially serving as their unique network name.

Authentication and encryption mechanisms like WPA2 or WPA3 are employed to ensure secure data transmission by authenticating device connections and safeguarding against unauthorized access.

## Types of WiFi

**802.11 b/g/n:** These are older WiFi standards operating primarily in the 2.4 GHz frequency band. They offer relatively slower speeds compared to newer standards.

**802.11 ac:** Also known as WiFi 5, this standard operates in both the 2.4 GHz and 5 GHz bands, providing faster speeds and improved performance compared to older standards.

**802.11 ax:** Also referred to as WiFi 6, this is the latest WiFi standard offering even higher speeds, lower latency, and improved efficiency, especially in high-density environments.

## Various types of WiFi attacks pose security risks:

**Eavesdropping (Passive Attacks):** Unauthorized interception of WiFi signals enables attackers to capture sensitive information like passwords or financial data without actively participating in the network.

**Man-in-the-Middle (MITM) Attacks:** Attackers intercept communication between two parties, potentially altering or eavesdropping on transmitted data.

**Brute Force Attacks:** By systematically trying all possible password combinations, attackers attempt to crack WiFi passwords.

**Evil Twin Attacks:** Rogue access points, mimicking legitimate networks' SSIDs, deceive users into connecting to them, potentially compromising their data.

**Denial of Service (DoS) Attacks:** Attackers flood WiFi networks with excessive traffic, rendering them inaccessible to legitimate users.

**WPS Vulnerabilities:** While simplifying device connections, WiFi Protected Setup (WPS) can introduce security flaws if improperly configured, allowing unauthorized access.

## Connect the wireless adapter:

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/60baf0c5-209c-4547-b47e-0d0c55a9654b)

We enable monitor mode in the adapter in the adapter.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/6ba29d98-13b0-43ce-93ba-82790d495ff9)

### Perform Wi-Fi fingerprinting:

### Wifite
We switched to sudo user and started Wifite and scanned the wifi network around the area.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/889c5dea-3c1a-4cdc-b90b-62297360d769)

So we can see it shows all the available networks and how many clients are connected to it.

### Create an Access point with any Wi-Fi encryption standard and start testing the security of that connection using any Wi-Fi security testing tools, which should include (Aircrack-Ng, Wifite, not limited). Try to capture the 4-way handshake using these methods.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/2b5b2780-c5b3-4d97-9743-096e1f11b9f8)

So our target here Target so we will be attacking this network and it's using the wpa-p

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/24b23af9-6bea-4bf9-b48c-66188100db49)

So it de-authenticates the clients that are connected to the target network try to capture the handshake.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/7c30a5c2-acd8-4b4d-a3e1-8bafaa06e13b)

**It saves it as a pcap file and tries to crack the password using the specified wordlist and we can see the key after cracking the i.e. 12345678.**
**So we try to analyze the wireshark pcap that is saved along with this we can see that the 4-hand shake was captured.**

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/d96d89c7-b9b5-4bf5-b548-4e7366de8077)

Also you have to create your dictionary file for cracking the passwords.

To generate a wordlist, we can use the crunch command.

crunch 8 12 012345678abcdefghijklmnopqrstuvwxyz -o wordlist.txt

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/63f18f18-2765-49c5-9d14-bf358395d792)

Use Rouge AP (WifiPhisher) to create an Evil twin, perform a basic phishing attack using this rouge AP, and document the difference between the two attacks you have performed.

We have install WifiPhisher. sudo apt install WifiPhisher

When run WifiPhisher we have to select which wifi fake have to create.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/7400d9cc-759c-4fc4-af30-ad7d6b303c24)

We have to select what phishing we have to perform we have selected auth login.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/518581de-802a-4f07-b32d-4904bf72ca35)

So with the help of WifiPhisher, we created a fake Amrita Wi-Fi and we will try to connect to it.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/d2e839bd-eff0-4534-bd72-ebcaa0ac45f0)

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/784d0ff8-9bd0-4ffe-a6c4-b88bf3934177)

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/2f1dee97-390e-4859-a104-bc07fdcc39a7)

And in the android device, we are getting a web page asking for a password.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/0b9f5c76-f82c-4af0-816b-7ffd3c9b4ecc)

When we enter the password in the website it reflects when we close the tool.

![image](https://github.com/RagulKrishnan21/Learn-the-basic-workings-of-Wi-Fi-and-its-types-with-various-types-of-attacks-on-it./assets/140303514/54b2e374-f01e-4ca2-a898-b62e8a011fcb)


### Learn the protocol level working of WPA3 and how it differs from WPA2.

**Wi-Fi Protected Access 3 (WPA3)** serves as the successor to WPA2, bolstering security measures and addressing vulnerabilities found in its predecessor.
Key Establishment and Authentication: WPA3 introduces Simultaneous Authentication of Equals (SAE), a handshake protocol based on the DragonFly Key Exchange Protocol. This protocol mitigates vulnerabilities present in WPA2's four-way handshake, rendering WPA3 resilient to offline dictionary attacks and password guessing.

**Encryption:** WPA3 introduces support for Galois Counter Mode (GCMP), offering security akin to Chaining Message Authentication Code Protocol (CCMP) while being more efficient in terms of processing power. This efficiency improvement can enhance device's battery life.
Protection against Brute Force Attacks: WPA3 implements stronger defences against brute force attacks by utilizing a hash-to-group feature in the Dragonfly handshake protocol. This significantly heightens the difficulty for attackers attempting to guess passphrases through repeated brute force attempts.

**Forward Secrecy:** WPA3 provides perfect forward secrecy, ensuring that even if an attacker compromises the network's security key in the future, they cannot decrypt past data transmitted within the network.



