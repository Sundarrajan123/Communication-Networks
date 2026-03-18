## INTRODUCTION TO FIREWALLS AND TYPES 
 
## 1.Introduction: 
A firewall is a network security system that monitors and controls incoming and outgoing tra	ic based on predefined security rules, acting as a barrier between trusted internal networks and untrusted external networks. It protects systems from malware and unauthorized access by filtering data packets. Firewalls can be hardware, software, or cloud-based. 

 <img width="924" height="424" alt="image" src="https://github.com/user-attachments/assets/f5bd9f43-17c9-48fd-98b6-cabe30451e20" />

  
 
## 2.Types of Firewalls Defined and Explained: 
 
### What Are the Different Types of Firewalls? 

<img width="816" height="399" alt="image" src="https://github.com/user-attachments/assets/7f3709ec-0922-4277-a605-0c55c05f04ef" />

  
There are many types of firewalls, often categorized by system protected, form factor, network placement, and data filtering method, including: 

• Network firewall 

• Host-based firewall

• Hardware firewall 

• Software firewall 

• Internal firewall 

• Distributed firewall 

• Perimeter firewall 

• Next-generation firewall (NGFW) 

• Packet filtering firewall 

• Circuit level gateway 

• Web application firewall 

• Proxy firewall 

• Stateful inspection firewall 
 
## 3.Capabilities of Modern Firewalls: 
 
•	Since their inception, firewalls have remained a network security cornerstone. As technology has evolved, so have firewall capabilities and deployment methods. 
 
•	Advancements in technology have led to the emergence of many firewall variations. The broad range of terms and options can be confusing. Di	erent firewalls perform distinct functions, which is one way to establish distinctions between types. A common method for categorizing firewall types is by the system they protect, form factor, placement within network infrastructure, and data filtering method. 
 
 
•	Organizations may require multiple firewall types for e	ective network security. It’s also important to note that one firewall product can deliver multiple firewall types.

## 4.Firewall Types by Systems Protected: 

  <img width="940" height="392" alt="image" src="https://github.com/user-attachments/assets/4a0f3029-fe5b-42fb-9235-dbff8e5d9890" />

## Network Firewall: 
•	A network firewall is positioned at the juncture between trusted and untrusted networks, such as internal systems and the internet. Its primary role is to monitor, control, and decide on the validity of incoming and outgoing tra ic based on a predefined set of rules. These rules are designed to prevent unauthorized access and maintain network integrity. 
 
•	The operational function of a network firewall lies in its ability to scrutinize each data packet. By comparing packet attributes like source and destination IP addresses, protocol, and port numbers to its established rules, it e ectively blocks potential threats or undesired data flow. Whether implemented as hardware, software, or both, its placement ensures comprehensive tra	ic screening. 
 
•	Beyond simple tra ic regulation, network firewalls o	er logging capabilities. Logs assist administrators in tracking and probing suspicious activities. 
 
 
## 5.Host-Based Firewall: 

<img width="940" height="345" alt="image" src="https://github.com/user-attachments/assets/f28d2b4c-2d27-41b2-8658-cf8675ba80b0" />

  
## Host-Based Firewall: 
•	A host-based firewall is software that operates on a singular device within a network. It is installed directly onto individual computers or devices, o	ering a focused layer of protection against potential threats. By examining the incoming and outgoing tra	ic of that specific device, it e ectively filters harmful content, ensuring that malware, viruses, and other malicious activities do not infiltrate the system. 
 
•	In environments where network security is paramount, host-based firewalls complement perimeter-based solutions. While perimeter defenses secure the broader network's boundaries, host-based firewalls bolster security at the device level. This dual protection strategy ensures that even if a threat surpasses the network's primary defenses, individual computers remain shielded. 
 
 
## 6.Firewall Types by Form Factors: 

<img width="919" height="372" alt="image" src="https://github.com/user-attachments/assets/6888254d-a73f-4357-863c-6d851939adc3" />

 
  
 ## Hardware Firewall: 
•	A hardware firewall is a physical device placed between a computer or network and its connection to the internet. It operates independently of the host device, examining inbound and outbound tra ic to ensure compliance with set security rules. By actively analyzing packets of data, the hardware firewall can identify and block threats, providing a robust barrier against potential cyber intrusions. 
 
•	The operation of a hardware firewall involves connecting it directly between the internet source and the target network or system. Once implemented, all internet tra	ic, whether incoming or outgoing, must pass through this device. As it inspects each data packet, decisions are made based on predefined security policies. Malicious or suspicious tra	ic is blocked, so only safe and legitimate data reaches the internal network. Threats are intercepted before reaching internal systems, o ering a proactive approach to network security. 
 
## 7.Software Firewall: 

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/17d6e559-392d-4817-8542-3b838122bf77" />

  
## Software Firewall: 
•	A software firewall is a firewall in a software form factor rather than a physical appliance, which can be deployed on servers or virtual machines to secure cloud environments. 
 
•	Software firewalls are designed to protect sensitive data, workloads and applications in environments wherein it is di icult or impossible to deploy physical firewalls. 
 
•	Software firewalls embody the same firewall technology as hardware firewalls (also known as next-generation firewalls or NGFWs). They o	er multiple deployment options to match the needs of hybrid/multi-cloud environments and modern cloud applications. Software firewalls can be deployed into any virtualized network or cloud environment.

## 8.Hardware Firewall vs. Software Firewall: 
•	A hardware firewall is a standalone physical device positioned between the network and its connected devices. It monitors and controls both incoming and outgoing network tra	ic based on predefined security policies. Deployment of a hardware firewall requires skilled personnel to ensure proper setup and ongoing management. 
 
•	On the other hand, a software firewall operates within a server or virtual machine. This type of firewall runs on a security-centric operating system, typically layered over generic hardware resources. It can often be rapidly implemented using cloud automation tools. 
 
•	Both hardware and software firewalls provide essential protection for network security, with their choice          determined by specific requirements and deployment contexts. 
 
 
## 9.Firewall Types by Placement within Network Infrastructure: 

<img width="940" height="402" alt="image" src="https://github.com/user-attachments/assets/5c09d3b0-859c-4bc8-b294-97551eb96098" />

 
  
## Internal Firewall: 
•	An internal firewall functions primarily within a network's confines, targeting security threats that may have already penetrated the perimeter defenses. Unlike external or perimeter firewalls which focus on incoming external threats, internal firewalls concentrate on the tra ic between devices within the network. This is relevant because not all threats originate from the internet. Issues can arise from within an organization, be it unintentional employee errors or malicious intentions. 
 
## 10. Distributed Firewall: 

<img width="940" height="511" alt="image" src="https://github.com/user-attachments/assets/205191f4-53de-48bd-b820-bd0dc87904bb" />

  
## Distributed Firewall: 
 
•	A distributed firewall is a network security mechanism designed to safeguard an organization's entire infrastructure. Unlike traditional firewalls, which are typically concentrated on a single node or device, distributed firewalls operate across a network. They harness the capabilities of multiple devices to monitor and regulate tra ic, ensuring consistent and complete protection. 
 
## 11.Perimeter Firewall: 

<img width="1005" height="706" alt="image" src="https://github.com/user-attachments/assets/cfadf30b-d120-4e5a-8ea5-5307630a0348" />

  
## Perimeter Firewall: 
•	A perimeter firewall establishes the boundary between a private network and the public domain of the internet. Functioning as the primary defense, this type of firewall meticulously inspects every data byte attempting to pass through. This safeguards the private network from unwarranted and potentially harmful data. A significant role of a perimeter firewall involves di	erentiating and subsequently allowing or disallowing tra ic based on pre-defined parameters, ensuring only legitimate and safe data gains entry. 
 
•	The e	icacy of a perimeter firewall hinges on its ability to recognize and discern the nature of data packets. It examines both the header information and the payload of each packet to determine intent. This level of examination aids in the identification of potential threats, like malware or indications of a looming cyberattack, facilitating timely preventive action. 
 
## 12.Firewall Types by Data Filtering Method: 

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/2e8ce2d7-a388-477c-846b-b2e17f0202ea" />

  
 
## Next-generation firewall: 
•	A next-generation firewall (NGFW) extends the capabilities of traditional firewalls, o	ering more comprehensive security solutions. Unlike their predecessors focused primarily on stateful inspection, NGFWs provide enhanced features to understand and control application tra ic, integrate intrusion prevention mechanisms, and utilize cloud-sourced threat intelligence. This evolved approach ensures a more meticulous inspection of data packets, accounting for the intricate nuances of modern cyber threats. 
 
•	Beyond access control, NGFWs are adept at addressing modern challenges like advanced malware and sophisticated application-layer attacks. They delve deeper into the data, examining the nature of the tra	ic and identifying patterns that could signal potential threats.

## 13.Packet Filtering Firewall: 

<img width="940" height="384" alt="image" src="https://github.com/user-attachments/assets/6cfc94ad-5820-4125-a47d-ecc80f3e7c70" />

  
 
## Packet Filtering Firewall: 
•	Packet filtering firewalls operate at the network layer, responsible for regulating the flow of data packets between networks. These firewalls rely on pre-defined rules that evaluate specific attributes of the packets such as source IP, destination IP, ports, and protocols. If the attributes match the established rules, the packet is allowed to pass through. If not, the packet is blocked. 
 
•	Types of packet filtering firewalls can be further broken down into static packet-filtering firewalls, dynamic packet-filtering firewalls, stateless packet-filtering firewalls, stateful packet-filtering firewalls. 
 
## 14.Circuit Level Gateway: 

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/e42d5978-a571-4ab8-9f10-3cb8f1e998df" />

  
## Circuit Level Gateway: 
•	A circuit-level gateway functions primarily at the session layer of the OSI model. Its role is to oversee and validate the handshaking process between packets, specifically for TCP and UDP connections. By examining the handshake process and the IP addresses associated with packets, this firewall identifies legitimate tra	ic and deters unauthorized access. A circuit-level gateway primarily focuses on header information, ensuring the tra	ic aligns with the firewall's rule set without delving into the actual content of the data packets. 
 
•	When a user seeks to initiate a connection with a remote host, the circuit-level gateway establishes a circuit, which is essentially a virtual connection between the user and intended host. This gateway then supervises the tra	ic traversing this circuit.  
 
## 15.Web Application Firewall: 

<img width="940" height="347" alt="image" src="https://github.com/user-attachments/assets/742b6fa0-b2e1-4f69-966a-9aa773b1e3ff" />

  
## Web Application Firewall: 
 
•	A web application firewall, commonly referred to as WAF, serves as a specialized layer of protection for web applications, web servers, and APIs. It functions by examining and filtering HTTP tra ic, thereby safeguarding web applications from threats like cross-site-scripting (XSS), SQL injection, and file inclusion. WAFs di erentiate themselves by operating at Layer 7, specifically targeting application layer threats. 
 
•	Positioned in front of web applications, WAFs act as reverse proxies. This means that they intercept and inspect requests bound for the web application, ensuring only legitimate tra ic passes through. Any suspicious or malicious tra	ic is promptly blocked, preventing potential attacks. This architecture not only enhances the security of web applications but aids in shielding applications from direct exposure to internet threats. 
 
•	To maintain e iciency, WAFs employ policies or sets of rules. These rules help the firewall discern between benign and potentially malicious tra ic. Adjustments to these policies can be executed swiftly, allowing for immediate response to emerging threats or changing attack patterns. Regular updates to these rules are crucial. 
 
## 16.Proxy Firewall: 

<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/2412837b-c3bd-401e-b392-613b49e21994" />

 
  
## Proxy Firewall: 
•	A proxy firewall stands as a vital defense mechanism for networks, operating at the application layer. Also referred to as an application firewall or gateway firewall, it primarily functions as an intermediary, filtering messages between computer systems and external servers. By doing so, it safeguards network resources from potential cyber threats. 
 
## 17.Stateful Inspection Firewall: 

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/944d51a8-546b-45ff-85d5-cc6bb566538c" />

  
## Stateful Inspection Firewall: 
 
•	Stateful inspection firewalls are integral in active network connection monitoring. By tracking these connections, they analyze the context of incoming and outgoing traffic, ensuring only safe data packets traverse the network. Located at Layers 3 and 4 of the Open Systems Interconnection (OSI) model, their primary function is to filter traffic based on its state and context.  
 
## 18.Conclusion: 
•	Firewalls are an essential part of modern network security, acting as a protective barrier between trusted and untrusted networks. They monitor and control incoming and outgoing traffic based on predefined rules, helping to prevent unauthorized access and cyber threats. 
Firewalls improve data security, maintain privacy, and support safe communication over the internet.  
