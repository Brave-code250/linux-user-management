# Department Group Management

## Objective
Create four department groups to manage employee access
and permissions within TechBridge Solutions.

## Environment
- Operating System: Oracle Linux Server 10.2
- Virtualization: VMware Workstation

## Department Groups

| Department | Group Name |
|------------|------------|
| IT |  IT_Team |
| Human Resources | HR_Team |
| Sales | Sales_Team |
| Management | Management |

## Implementation

```bash
sudo groupadd IT_Team
sudo groupadd HR_Team
sudo groupadd Sales_Team
sudo groupadd Management
```

## Verification

```bash
getent group IT_Team HR_Team Sales_Team Management
```

## Results
All four department groups were successfully created.
IT_Team:x:1001:
HR_Team:x:1002:
Sales_Team:x:1003:
Management:x:1004:

## Skills Demonstrated
- Linux group administration
- Group verification
- Administrative privileges
- Department-based access control planning

