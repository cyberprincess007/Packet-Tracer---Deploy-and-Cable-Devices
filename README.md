# Packet-Tracer---Deploy-and-Cable-Devices
## Objective
Deploy switches and PCs in Cisco Packet Tracer and connect them with appropriate Ethernet cabling to create a basic functional network.

## Tools Used
- Cisco Packet Tracer (latest version)

## Summary of Tasks
1. **Deploy the Devices**
   - Navigated to the **Device-Type Selection Box** to identify categories and subcategories of devices.
   - Selected the **Switches** category and deployed two **2960 switches** into the workspace above `Switch0` and `Switch1`.
   - Selected the **End Devices** category and deployed six **PC-PT** computers into the workspace.

2. **Cable the PCs to the Switches**
   - Chose the **Connections** category (lightning bolt icon) and selected the **Copper Straight-Through** cable.
   - Connected:
     - `PC0` FastEthernet0 → `Switch0` FastEthernet0/1
     - `PC1` FastEthernet0 → `Switch0` FastEthernet0/2
     - `PC2` FastEthernet0 → `Switch0` FastEthernet0/3
     - `PC3` FastEthernet0 → `Switch1` FastEthernet0/1
     - `PC4` FastEthernet0 → `Switch1` FastEthernet0/2
     - `PC5` FastEthernet0 → `Switch1` FastEthernet0/3
   - Observed blinking link lights (amber/green) that confirmed connection.

3. **Connect the Switches**
   - Selected the **Copper Cross-Over** cable.
   - Connected:
     - `Switch0` GigabitEthernet0/1 → `Switch1` GigabitEthernet0/1
   - Observed amber link lights that turned green after a short delay.

## Outcome
- Successfully deployed multiple network devices in Cisco Packet Tracer.
- Connected devices using correct cabling types based on networking standards.
- Verified connectivity through visual link indicators.

## Skills Demonstrated
- Basic network topology design
- Device deployment in Cisco Packet Tracer
- Ethernet cabling standards (straight-through vs. cross-over)
- Understanding and verification of link light indicators
- Layer 2 networking fundamentals
