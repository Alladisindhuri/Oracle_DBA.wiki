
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
1.1 Tenanacy: In Tenancy we create comparments.
1. Servers 2. Databases 3. Network

1.2 Server:

## 14th OCT 2025:
1) Key points:
* We create tenancy to migrate clients applications, softwares
* In tenancy we create different compartments to compute, network, database. 
* Inside the compartment we need network to communicate with the resources in compartment.
* There are two types of Networks> 1. private network: within tenancy 2. Public network: To send data packets outside tenancy i.e to access internet
* There needs to be connectivity with private and public networks. Private Network is connected to public and send data outside tenancy.
* Every application needs a Landing Zone. We need to create Landing Zone.

## 1.1 Creating a compartment:
@ 00:18:00