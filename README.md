# Police-Forensic-Investigation-Scenario-PCAP-Analysis

## ABSTRACT
This project report presents the methodology and findings of a forensic investigation conducted on a PCAP (Packet Capture) file. The PCAP file was generated through network traffic monitoring using specialized tools and techniques. The primary objective of this investigation was to analyze the network traffic captured in the PCAP file to identify potential security incidents, anomalies, or malicious activities.

The investigation involved various stages, including data extraction, packet analysis, timeline reconstruction, and correlation of events. Advanced forensic tools and methodologies were employed to dissect the network traffic and uncover hidden patterns or indicators of compromise.

The investigation's key findings include identifying suspicious network activities, such as unauthorized access attempts, data exfiltration, and malware communications. Additionally, the timeline reconstruction helped us understand the events leading up to and following potential security incidents.
The forensic analysis provided valuable insights into the network's security posture, potential vulnerabilities, and areas for improvement in the organization's security infrastructure. The findings of this investigation can be used to enhance threat detection, incident response capabilities, and overall cybersecurity resilience.

This project underscores the importance of proactive network monitoring, forensic analysis, and incident response in safeguarding against cyber threats and ensuring the integrity and confidentiality of digital assets. Further research and experimentation in this area are recommended to stay abreast of evolving cyber threats and forensic methodologies.

## 1. Introduction
In cybersecurity, the ability to conduct effective forensic investigations plays a pivotal role in identifying, analyzing, and mitigating potential threats to digital systems. In this project, a comprehensive forensic investigation is undertaken, centered around a Packet Capture (PCAP) file generated from network traffic.
The PCAP file serves as a rich repository of information, capturing various network packets exchanged between systems within a network. By analyzing this data, insights into network behavior, potential security breaches, and malicious activities can be gleaned, empowering cybersecurity professionals to make informed decisions to safeguard critical assets.
This project delves into the intricate process of conducting a forensic investigation of the contents of a PCAP file. Through a systematic approach encompassing data extraction, packet analysis, and threat identification, the goal is to uncover any anomalies, suspicious patterns, or security incidents within the network traffic.
Furthermore, this report outlines the methodologies, tools, and techniques employed throughout the forensic investigation, providing a comprehensive understanding of the processes involved in analyzing network traffic data. Additionally, it discusses the significance of such investigations in enhancing overall cybersecurity posture and mitigating potential risks to organizational assets.

## 2. MATERIALS AND METHODS
#### 2.1 Scenario
We were with a police unit, searching a single man’s house who was suspected of downloading, sharing, and storing child abuse material. When we entered the house, we saw he had several computers running, some without screens attached, some with Windows, and some with Linux. Our work was divided into two parts:
- A. Help the local police get an overview of the equipment in the house to ensure that no equipment is physically hidden.

- B. Document the traffic you can see to help in the further investigation and to bring in for testimony in court if needed.

#### 2.2 Materials Used
- Four systems
- A router
- A switch
- Network analysis tools like Wireshark, NetworkMiner

The environment setup was built as shown in the figure below. As the diagram below Fig [1] depicts, we have used one system as the network analyzer to capture the files. There was a server network and one local network.

<img width="737" height="687" alt="environsetup" src="https://github.com/user-attachments/assets/6f021f4a-9680-48b1-a849-a65760ed87c8" />

In this scenario, a local network comprises several computers connected to a router. This network is used by individuals for various purposes, including torrent downloads, accessing the Tor network, and file transfers using FTP (File Transfer Protocol).
On the other hand, there's a separate server network maintained by an individual. This server network hosts various services, including web hosting, email servers, and file storage.

Unknown to the local network users, the server network contains illicit content, specifically child abuse materials, which are being hosted and distributed through hidden directories and encrypted channels.

The users on the local network engage in torrent downloads, accessing the Tor network for anonymous browsing and possibly accessing illicit content and transferring files using FTP for various purposes.

During a cyber forensic investigation, we have been alerted to suspicious activities on both networks. We conducted a thorough analysis of network traffic, logs, and system files to identify any illegal activities, including the distribution or possession of child abuse materials.

We focused on tracing the origins and destinations of network traffic, examining communication patterns, and identifying any anomalies or suspicious behavior. Through this process, we would aim to gather evidence to support legal action against individuals involved in illegal activities, such as accessing or distributing child abuse materials.

## 3. RESULTS AND DISCUSSIONS
For the scenario outlined, Wireshark, a powerful network protocol analyzer, was a critical tool in the investigation process. Wireshark's capabilities enabled us to capture and analyze network traffic in real-time, providing a comprehensive view of data exchanges within the local and server networks. By examining the PCAP file generated by Wireshark, we could meticulously scrutinize communication patterns, identify suspicious activities, and unearth evidence relevant to the case, such as illicit content distribution or unauthorized access. NetworkMiner is a popular network forensic analysis tool that assists in extracting files downloaded through Tor and detecting evidence of ARP spoofing, ultimately playing a pivotal role in uncovering vital evidence crucial for prosecuting offenders involved in child abuse crimes.

## 3.1 Protocol Hierarchy
As part of the evidence collection, we first analyzed the protocol hierarchy; if you suspect a host's integrity has been compromised, always check the Protocol Hierarchy window.

This tree shows all the protocols included in the capture, as shown in Fig [2]. Each row contains a statistical value for one protocol. Understanding the type of traffic contained in the PCAP is usually helpful.

<img width="1320" height="772" alt="PH1" src="https://github.com/user-attachments/assets/92071d3a-ad24-4d0b-a9c2-c48d41b692a0" />

As we go through the hierarchy, we can see the word Data under TCP, as shown in Fig [3], which means Wireshark doesn’t recognize the application that runs over TCP. So, it just drops it as Data.

<img width="1320" height="772" alt="PH2" src="https://github.com/user-attachments/assets/4d3342eb-0c87-4d6f-ab69-38848c3a63d6" />

Selecting data as a filter, as shown in Fig [4], we can see the port numbers 57561 and 11731, which Wireshark didn’t recognize this traffic and leave it as TCP in the protocol column.

<img width="1651" height="471" alt="Data filter" src="https://github.com/user-attachments/assets/eea194d3-903c-4a96-97a2-43a4b352f2e2" />

It must be Internet Relay Chat (IRC) traffic traveling over a non-standard port number. Hence, Wireshark doesn’t recognize what it is and drops it as Data. The delta time is much different from the time of the data filter, in Fig [5], which also suggests suspicious activity.

<img width="827" height="471" alt="Datatimestamp" src="https://github.com/user-attachments/assets/dc0db617-ae25-4ed4-acce-f65d05641669" />

#### 3.2 IP Address Found
Next, we analyzed the IP addresses connected to the server. We could also get these IP addresses from the PCAP file.
- 192.168.1.3
- 192.168.1.4
- 192.168.1.6

Hence, it can be concluded that three systems were connected to the server network (192.168.100.3).

#### 3.3 Clear Text Traffic
Our next step was to check for clear text, passwords, and usernames for accessing the system. And we could get some evidence for that. The given screenshot, as Fig [6], proves that they have tried to use passwords and user IDs to gain access to the system.

<img width="632" height="312" alt="idpass" src="https://github.com/user-attachments/assets/b7af65a2-0353-4ea2-85c7-51fa0a3f404f" />

It is also evident from Fig [6] that he has tried to download a file named care-for-child-Development.pdf from the server network by accessing the server.

#### 3.4 Extraction of Files
We also extracted the HTTP object list, which would give additional evidence on the files he has used, as in Fig [7].

<img width="751" height="549" alt="http" src="https://github.com/user-attachments/assets/b76e0dc8-e367-404e-8495-b5ea2240ed57" />

We extracted those files shown in Fig [7] and uploaded them to the VirusTotal website, and we couldn’t find any malicious files. 

#### 3.5 Presence of Onion Routing (Tor)
Despite Wireshark's best efforts, we could not extract the PDF file because the FTP-Data object list was empty, which suggested private browsing had taken place.

For that purpose, we need to analyze any Tor presence. A unique way to identify TOR traffic is to look at the default port number that TOR uses, port number 9001. Monitoring TOR traffic with Wireshark is simple by setting up a TCP port filter like tcp.port == 9001, as shown in Fig [8].

<img width="1604" height="467" alt="tor" src="https://github.com/user-attachments/assets/96c2c1c0-0bae-47ea-aa3e-13c30da7d7e3" />

Although port 9001 is officially designated as a port for "Microsoft SharePoint Authoring Environment" communications, TOR is configured to use this port number as both a source and destination port. There is no reason why TOR cannot be reconfigured to use any other TCP port numbers, but by default, TOR uses port 9001.

<img width="1025" height="321" alt="srcdestport" src="https://github.com/user-attachments/assets/34ab0be8-1ac9-4c57-9bcb-21e732e96cb1" />

It is possible to see the TOR traffic on the PCAP by filtering for port 9001, as shown in Fig [9]. It is also noteworthy that Wireshark analysis could provide the IP source and destination address information once the TOR traffic was located. The packet's destination address is 192.168.1.6, as shown in Fig [9]. The TOR client can later be analyzed and captured as unencrypted packets using this IP address. Identifying the TOR packets could determine which user has TOR installed.

Network Miner, a tool that extracts artifacts from networks, such as images, files, emails, etc., makes it possible to visualize Tor browsing. With the help of the tool, we could extract the pdf file from the PCAP, as shown in Fig [10].

<img width="672" height="545" alt="file" src="https://github.com/user-attachments/assets/10b426e6-73e0-4f1d-ac19-389dd2e941f9" />

It is evident that he used the Tor browser to download the file. 

#### 3.6 BitTorrent Activities
Upon further analysis, we thoroughly examined the PCAP file for any other suspicious activity. Wireshark recognizes the BitTorrent protocol. From the P2P network, BitTorrent downloads content using Torrent files.

Wireshark recorded a few BitTorrent activities, as shown in Fig [11]. The source address used for BitTorrent is 192.168.1.3.

<img width="1657" height="292" alt="bittottr" src="https://github.com/user-attachments/assets/9e470144-c93e-470f-ac04-675f5eb9841e" />

We could find out some hostnames shown in Fig [12]. However, neither of the types of files, such as .mp4 or .mov, were captured in the PCAP.

<img width="1236" height="506" alt="hostnames" src="https://github.com/user-attachments/assets/1c5c79c9-8de1-448f-9e26-094b8e9f5063" />

#### 3.7 ARP Spoofing
In addition, we found Address Resolution Protocol (ARP) spoofing or ARP poisoning, as final evidence to prove his suspicious activities. As shown in Fig [13], he did the ARP Spoofing on the IP address 192.168.1.4. One of the primary goals of ARP Spoofing is to eavesdrop on sensitive data transmitted over the network.

<img width="1121" height="517" alt="arpspoofin" src="https://github.com/user-attachments/assets/67c7d459-e673-4702-b948-0551c2dd1085" />

He might use it to intercept traffic to gather usernames and passwords (see Fig [6]), which can then be used for malicious activities like downloading child abuse materials.

## 4. CONCLUSION
In conclusion, our investigation into child abuse, aided by the analysis of the PCAP file, has yielded crucial evidence essential for prosecuting offenders and safeguarding vulnerable individuals. Through meticulous examination of network traffic and digital communications, we have successfully identified illicit activities, including the distribution and possession of child abuse materials. The evidence obtained from the analysis of the PCAP file serves as a cornerstone in building a robust case against perpetrators, ensuring justice is served, and protecting the welfare of victims. This investigation underscores the importance of leveraging advanced technological tools and expertise in combating online crimes, reaffirming the commitment to upholding the safety and security of our communities.

## Reference
1.Dark Web Browser: What Is Tor, Is It Safe & How to Use It | Avast.

2.TorPCAP - Tor Network Forensics (netresec.com)

3.BitTorrent - Packet Analysis with Wireshark [Book] (oreilly.com)

4.What is ARP Spoofing? How to Prevent & Protect – CrowdStrike

5.Wireshark Tutorial: Exporting Objects From a Pcap (paloaltonetworks.com)


