
## Day2:
**Introduction**

**PAAS:** Platform as a service is we need to use the product as it is.
**IAAS:** Infrastructure as a Service, we can onboard to cloud & we can customize the cloud as per existing need. we use infrastructure as a code, automate services, Gen AI is become important. Learn Multicloud. Master in Oracle and also learn Azure.

**Cloud & Data Center:**
Cloud is a rented Server. Oracle, amazon, Microsoft, google. They are keeping data in data center/server. Good Power supply is more important for DataCenter. 
They Look for stable power supply. 
Reasons for multiple data centers is to avoid down time for more time. So that is the reason we switch to other data center when current data center fails.

Availability Domain: They create multiple data centers in same region.
If one data center is failed in one region then they switch to another data center. This is called as Availability Domain.

Fault Domain: In the same AD we create a similar stucture in the different blocks/floors. If one server in AD fails we quickly switch to another server in the same AD. This is called Fault Domain.

AD is selected on the requirement of the client.

<img width="811" height="551" alt="image" src="https://github.com/user-attachments/assets/e36d760a-39db-4a6a-9838-bc40fcf659b0" />


Developer:
Architect: L1-cloud Admin,L2- Cloud Network admin, L3- Network architect,L4- automation SRE(site reliability engineer -terraform, devops(basics)), L5-IM(identity and access management engineer role).

## 04th OCT 2025:
1.1 Tenanacy: In Tenancy we get blank space called root. Under root we create comparments. Like
1. Servers 2. Databases 3. Network
 We can have child compartments and parent compartments. According to Oracle we can create maximum of 6 to 7 child compartments under a parent. But in real we restrict to 3 to 4 child compartments.

<img width="418" height="516" alt="image" src="https://github.com/user-attachments/assets/97bda321-9c6d-4a3b-8d88-14f10030b1a3" />


1.2 Server: A server is a computer program or device that provides a service to another computer program and its user, also known as the client. In a data center, the physical computer that a server program runs on is also frequently referred to as a server. That machine might be a dedicated server or it might be used for other purposes.
1. Servers are high configured computers.
2. Good Power supply
3. Network, we need network to communicate between server and Database. Two types of networks
i) **Public Network:**  Anything that Connects to internet is a public network.
ii)**Private Network:** Inside a tenancy if we need to communicate between one compartment and other compartment.(server communicates with database). With private network within tenanacy i can communicate with all the resourses. I cannot communicate outside tenancy.
## 1.1 Creating a compartment:
Steps:
1. Login to Oracle Cloud

<img width="1901" height="990" alt="image" src="https://github.com/user-attachments/assets/5b6eed68-ac3d-4f64-8a20-55b31275b9d2" />

2. click on Navigation menu or burger menu.

<img width="1919" height="922" alt="image" src="https://github.com/user-attachments/assets/77ddf61a-afed-4a3e-b4f8-b2829b43e2d4" />

3. Click on Identity and Security.

<img width="1915" height="918" alt="image" src="https://github.com/user-attachments/assets/98397039-623f-4568-9b19-49e503708db3" />

4. click on compartments. Compartments menu will be opened.

<img width="1916" height="965" alt="image" src="https://github.com/user-attachments/assets/284e882e-37a1-43c8-9856-41ea516a0cca" />

5. Now Click on Create compartment. Create compartment page will be opened. Now Provide name and description & click on create compartment.

<img width="1919" height="992" alt="image" src="https://github.com/user-attachments/assets/4573e91e-b993-4292-8675-176453665b91" />

<img width="1911" height="1013" alt="image" src="https://github.com/user-attachments/assets/a84b1705-2c26-4aa2-8ada-9f2064627705" />

6. Now refresh the page we can see the newly created compartment in the list of compartments.

<img width="1918" height="1015" alt="image" src="https://github.com/user-attachments/assets/e96c51e4-577d-4d55-a0d0-38802b15a795" />

7. Click on the Compartment Name to open.

<img width="1918" height="1028" alt="image" src="https://github.com/user-attachments/assets/85bc0c83-a298-48e7-b434-092dfca8d9cc" />

8. We can see the details/Information related to compartments.

<img width="1913" height="1009" alt="image" src="https://github.com/user-attachments/assets/c2a5c0a8-6989-4bfb-a95a-2915c941dbf1" />


9. To create a child compartment. Click on create compartment. (By this we can create the child compartment in the current compartment.)

<img width="1915" height="1016" alt="image" src="https://github.com/user-attachments/assets/7cd377be-3b57-423d-a954-637874bc80d8" />

10. Again the create compartment page will open. Provide the Name and description for the child compartment.(By default it will show current compartment as parent. we can also change this from the dropdown). Click on create compartment.

<img width="1905" height="1017" alt="image" src="https://github.com/user-attachments/assets/ee97ae61-134c-4016-b25c-b799cf03b50a" />
<img width="1898" height="972" alt="image" src="https://github.com/user-attachments/assets/0ce49cd5-9e38-4dee-b4c0-c1beb52bfeae" />

11.**Virtual Machine(VM):**

A VM is a "computer made of software" that runs on a physical computer. 
It has its own virtualized resources, such as CPU, memory, storage, and networking, just like a physical machine. 
A VM is completely isolated from the host machine and other VMs running on it. 
It is created and managed by specialized software called a [hypervisor](https://www.google.com/search?sca_esv=93059d63d912020b&rlz=1C1VDKB_enIN932IN932&sxsrf=AE3TifNHZa7gQvoH3qy2PYfzuV1b7I11lA%3A1761500333243&q=hypervisor&sa=X&ved=2ahUKEwio3omNtMKQAxVS9jgGHe51CBsQxccNegUIowIQAQ&mstk=AUtExfBLCkJjrdES8mv3QDk3cuFGEp8ROYrD_BBTjf7Ldw1xxTGBvTQVctffxtoVP4awwKnb-DDS3bC_CAfB2jeAn4HUOZmem2pWytGqM5SgfJba1SyMRlqbHmOODVTDwQ75NuniR5aTANOeClpNeO3ilXNNwyiVRi5FEfqiC38a_Hkg-5I&csui=3). 
How it works
A hypervisor is installed on the physical computer (the host). 
The hypervisor allocates a portion of the host's physical resources to the VM. 
You can then install an operating system (like Windows, Linux, etc.) and applications within this virtual environment. 
The VM operates independently, and any actions within it do not affect the host machine's primary operating system. 
This video explains how to set up a virtual machine:


## 14th OCT 2025:
1) Key points:
* We create tenancy to migrate clients applications, softwares
* In tenancy we create different compartments to compute, network, database. 
* Inside the compartment we need network to communicate with the resources in compartment.
* There are two types of Networks> 1. private network: within tenancy 2. Public network: To send data packets outside tenancy i.e to access internet
* There needs to be connectivity with private and public networks. Private Network is connected to public and send data outside tenancy.
* Every application needs a Landing Zone. We need to create Landing Zone. Under landing zone compartment creation, network creation.

Landing Zone:
A landing zone is a pre-configured, secure, and well-architected cloud environment that provides a foundation for an organization to deploy workloads and applications. It includes a set of core services, such as account structure, networking, identity and access management, security, and governance, to ensure consistency and compliance from the start.

Before we have created a Network compartment. In that compartment, I want to create a virtual Network.

Steps to create Virtual Network:

1. Click on navigation menu. Click on Networking. Networking menu is opened.

<img width="1919" height="1005" alt="image" src="https://github.com/user-attachments/assets/7d61eb33-83f1-47d9-81d5-0953705d758b" />

2. Click on Virtual Cloud Networks

<img width="1917" height="1012" alt="image" src="https://github.com/user-attachments/assets/1e5ef322-d533-4aee-90ef-349f84936037" />

<img width="1919" height="1014" alt="image" src="https://github.com/user-attachments/assets/2ad401e5-d464-4b7c-b708-226cd1c51113" />

3. Now create VCN through wizards. Click on Actions. Then click on Start VCN Wizard.

<img width="1918" height="1076" alt="image" src="https://github.com/user-attachments/assets/39e65d61-e278-4762-8203-ab58b3a00487" />

4. Now two wizards are displayed. 
1. Create VCN with internet connectivity
2. Add Internet connectivity and site - site VPN to a VCN

Select "Create VCN with internet connectivity" and click on "Start VCN Wizard".

<img width="1872" height="972" alt="image" src="https://github.com/user-attachments/assets/3fa0c76b-90a2-40d7-bf8c-5dfe71653483" />

<img width="1901" height="986" alt="image" src="https://github.com/user-attachments/assets/601c1182-cee1-4790-9d94-74b087cb7133" />

<img width="1905" height="981" alt="image" src="https://github.com/user-attachments/assets/f170c7f8-1d8a-41f8-90e8-73440058e63a" />

<img width="1916" height="1019" alt="image" src="https://github.com/user-attachments/assets/374c144c-cd16-44dc-9897-44e88d994d8f" />

<img width="1901" height="973" alt="image" src="https://github.com/user-attachments/assets/ea3e4ee3-6f8b-432a-b361-515368d3c089" />

<img width="1895" height="979" alt="image" src="https://github.com/user-attachments/assets/bb1f11b9-e6c8-4eda-843a-aed13b3b7b9f" />

To know public Ip: go to what is my IP:
To know private Ip address: Go to cmd prompt: ipconfig
Three series for private:
1)10.0.0.0
2)172.16.0.0
3)192.168.0.0
Remaining all other series can be used for public networks.
Tool box to Calculate subnet: search google for [mtoolbox subnetcalculator](https://mxtoolbox.com/subnetcalculator.aspx)

<img width="931" height="842" alt="image" src="https://github.com/user-attachments/assets/4d3f967f-6651-49a3-bb9c-46d2ae82535a" />

<img width="925" height="936" alt="image" src="https://github.com/user-attachments/assets/20a5b83e-8431-4d84-a954-9455d7d67837" />

<img width="924" height="710" alt="image" src="https://github.com/user-attachments/assets/18c8b8b5-320f-4f83-bc19-fdceb475d4eb" />

Based on the selection of sider the range of the network is decided.

In Cloud: give the Ip address with subnet in Configure VCN field.

<img width="1905" height="1010" alt="image" src="https://github.com/user-attachments/assets/c3c2a892-22b6-4cbb-9bf7-9338f375b5b4" />

<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/3f5e2a66-4c97-41fa-9157-cc30999661ef" />

<img width="1911" height="1017" alt="image" src="https://github.com/user-attachments/assets/d8aa2809-c46f-4dec-823b-ff2fc64226f3" />

Now click on "Next"

Check the info before creating

<img width="1894" height="1004" alt="image" src="https://github.com/user-attachments/assets/8904202a-47d2-45ff-998d-3157321e8ff5" />
<img width="1919" height="1016" alt="image" src="https://github.com/user-attachments/assets/362223f5-89d5-4426-a5c9-639bcde8e643" />
<img width="1901" height="971" alt="image" src="https://github.com/user-attachments/assets/d12cc035-cafa-4475-a676-145942a5215d" />
<img width="1919" height="1017" alt="image" src="https://github.com/user-attachments/assets/0145c1af-d9e8-4385-b250-52c6310575d6" />
<img width="1904" height="1004" alt="image" src="https://github.com/user-attachments/assets/69ee4223-780c-43dd-98d9-29d8a0042128" />
<img width="1912" height="1017" alt="image" src="https://github.com/user-attachments/assets/3b83076e-75f0-42e6-995a-bc5c0780e534" />

Now click on create. It will create resources.
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/32904206-6c58-4249-9921-ea552d9f00ba" />

click on View VCN.

<img width="1900" height="1015" alt="image" src="https://github.com/user-attachments/assets/ab68ce8d-15d3-4430-80a1-116b1c41ef5a" />
OCID:ocid1.vcn.oc1.iad.amaaaaaanzgirfaa5zz4qhtpcnzikemsxndngtgqft7ycdxppinbalz2grqq

## Creating an instance:

Note: please delete instance ASAP because it is chargeable.

* To create an instance go to compute.(It means Creating a computer in OCI)
* Go to Navigational menu and click on compute. Now click on instance.

<img width="1916" height="979" alt="image" src="https://github.com/user-attachments/assets/36ecd9e6-5d0c-4332-8e1f-8c0f6457d15c" />
<img width="1919" height="990" alt="image" src="https://github.com/user-attachments/assets/adfc4bff-a650-46bd-a7db-9fbfe07d08b1" />
<img width="1905" height="1021" alt="image" src="https://github.com/user-attachments/assets/215c4c80-3526-43b6-845a-99873bb1d144" />

* Now click on Create instance.

<img width="1893" height="1027" alt="image" src="https://github.com/user-attachments/assets/7093ddb5-c3c6-4c20-b330-42f81bc49dad" />

* Now select the compartment. Create this in "compute" compartment which we have created earlier.

<img width="1919" height="986" alt="image" src="https://github.com/user-attachments/assets/c89ae3cd-b26d-4b0b-8301-11ccb68f5a4f" />

* To select the OS, click on change image. Oracle is free other are chargable.

<img width="1902" height="1037" alt="image" src="https://github.com/user-attachments/assets/75569ed6-5cdd-441e-8033-0a392d0b799c" />

<img width="1919" height="1008" alt="image" src="https://github.com/user-attachments/assets/8001a52e-4067-4df3-b47a-38bc185ab5e7" />

Change Shape: To select processor,ram,storage

<img width="1879" height="1009" alt="image" src="https://github.com/user-attachments/assets/494dac71-5823-40e2-af07-63d3a02abea6" />

<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/25546ca1-c611-4227-ae6b-376d15c61bb4" />

* Click on select shape.
* Click on Next to move to security. Leave the default settings. Click again on Next.
* Now it will be moved to Networking.
<img width="1912" height="1031" alt="image" src="https://github.com/user-attachments/assets/73fa3e44-9d46-4cc1-9db1-18c5d6910983" />






