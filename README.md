# secure-campus-vlan-acl-enforcemen
Layer 2 Multi-Switch Infrastructure & MAC Database Deep-Dive

This section validates the Layer 2 forwarding engine across the campus switch fabric. It ensures database consistency and proper propagation of broadcast domain tags across multiple distinct physical switches.

1. Campus VLAN Database Mapping
Verified that localized access switches are configured with uniform VLAN structures to maintain data integrity across the campus fabric:
Switch Node A Configuration: Ports `Fa0/1` and `Fa0/5` successfully bound to VLAN 10 (HR), `Fa0/2` and `Fa0/6` to VLAN 20 (IT), and `Fa0/3` to VLAN 30 (FINANCE).
Switch Node B Configuration: Dynamic expansion to include VLAN 40 (SERVER) assigned to access interface `Fa0/1` to isolate local data resources.

2. Dynamic 802.1Q Trunk Link Validation
To enable inter-switch communication, multi-vlan trunk paths were constructed and verified:
Configuration Verification: Physical interfaces `FastEthernet0/22`, `FastEthernet0/23`, and `FastEthernet0/24` are explicitly set to `switchport mode trunk`.
Trunking Verification: `show interfaces trunk` confirms that IEEE 802.1Q tagging is active across the native management link (VLAN 1) and safely forwards VLANs 1, 10, 20, 30, and 40 across the spine topology without pruning.

3. MAC Address Table Analysis Across Trunk Links
Analyzing the Layer 2 forwarding tables (`show mac address-table`) confirms that the switch fabric is correctly learning host network placements:
The switch maps multiple distinct host MAC addresses arriving dynamically over a single logical uplink interface (`Fa0/24`).
 The engine accurately separates these learned MAC targets into their respective logical domains (VLAN 1, 10, 20, 30), proving that traffic stays strictly separated as it crosses the switch fabric.

4. Physical Port Status & Link Negotiation
The `show interfaces status` dashboard confirms that all configured end-user and server links are negotiating operational states successfully:
Active endpoints are running at full-duplex (`a-full`) and standard FastEthernet speeds (`a-100`).
Confirms correct deployment of endpoints into data domains (VLAN 20, 30, and 40) based on strict hardware layout designs.
<img width="665" height="376" alt="SWitch3" src="https://github.com/user-attachments/assets/8922a796-f4b6-485e-973d-d38824377e4c" />
<img width="636" height="201" alt="switcgh" src="https://github.com/user-attachments/assets/5c13bf9a-5a53-4c34-83d6-212ed794fed5" />
<img width="757" height="382" alt="switcg2" src="https://github.com/user-attachments/assets/96ade4f2-e5a7-4710-bc67-f1f2752527af" />
<img width="668" height="402" alt="Sw2q" src="https://github.com/user-attachments/assets/857657db-c940-4465-ad4e-ef646fd1501e" />
<img width="484" height="469" alt="sw2d" src="https://github.com/user-attachments/assets/63807ce2-ffc6-4e2c-ba4a-8d2a9f1e0014" />
<img width="775" height="451" alt="SW2" src="https://github.com/user-attachments/assets/afd056c3-ca73-4c48-9e60-6435dcffde22" />
<img width="685" height="255" alt="SW1" src="https://github.com/user-attachments/assets/e7003241-b9a6-4d5e-ab1d-abe562e921c2" />
<img width="608" height="405" alt="SW" src="https://github.com/user-attachments/assets/3b89c633-ea35-4612-ab06-df50bb4ce8ca" />
<img width="655" height="413" alt="SW!" src="https://github.com/user-attachments/assets/d72ff5aa-1a08-48d1-9f57-3a512f7c8dfc" />

<img width="608" height="405" alt="SW" src="https://github.com/user-attachments/assets/be2ddebd-7f9f-489f-a8ed-7c42fd20de8e" />
<img width="655" height="413" alt="SW!" src="https://github.com/user-attachments/assets/5ea69074-65f6-4b75-acd8-46a816b3b035" />
