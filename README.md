# AZ-104-PART2
vnet,subnet,VM deployment

The list of VNET created some are basic, some are for backup

<img width="790" height="341" alt="image" src="https://github.com/user-attachments/assets/0cfb81d8-591f-4493-a5a7-705deb38cc1e" />

SUBNET 1
<img width="436" height="160" alt="image" src="https://github.com/user-attachments/assets/f1dc403b-640c-48f4-8934-c29c7caccf85" />

SUBNET 2 for another vnet

<img width="423" height="210" alt="image" src="https://github.com/user-attachments/assets/4da65d16-50d3-4969-bf6d-f962d36426f4" />


Create few network secruity groups only with inbliund and outbound rules to apply on VNET

Inbound rule

<img width="398" height="296" alt="image" src="https://github.com/user-attachments/assets/23f7721d-5f80-4ba4-8520-0f493ee2bf61" />

outbound rule

<img width="399" height="233" alt="image" src="https://github.com/user-attachments/assets/da167744-4b07-482b-98aa-9a7da1703a21" />


Create VM 

<img width="823" height="236" alt="image" src="https://github.com/user-attachments/assets/2dddef49-f827-4526-bc67-b6fa08cc213b" />

USE PEERING TO CONNECT 2 VMS

<img width="812" height="407" alt="image" src="https://github.com/user-attachments/assets/a4a3d9ca-03c3-4997-a56d-d5554dfe2e0b" />


POWERSHELL CMD TO TEST CONNECTION 

Test-NetConnection <CoreServicesVM private IP address> -port 3389


Route table to create custome role for routing 

<img width="836" height="192" alt="image" src="https://github.com/user-attachments/assets/124a1602-b4a8-48de-8d36-d8fb949c72a0" />










