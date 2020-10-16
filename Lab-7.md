# Mapping Drives Through Group Policy

The goal of this part of the lab is to create a Group Policy to map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group.

### Follow these steps to complete this:

1. Open Group Policy Management and create a new **Group Policy Object (GPO)** in the SYS255 **Organizational Unit (OU)**.

     * Note: The SYS255 OU should contain a "Groups" OU with a group called "Sales-Users" in it.

2. Ass the "Sales-Users" group to the Security Filter.

3. Remove "Authenticated Users" from the Security Filter.

4. Add "Domain Computers" to the Security Filter

5. Under the Delegation tab, click Advanced. For "Domain Computers", uncheck Allow for Apply Group Policy, and select Deny.

6. Right-click and Edit the GPO.

7. Find "Drive Maps" under User Configuration -> Preferences -> Drive Maps.

8. Right-click Drive Maps and select New -> Mapped Drive.

9. In the General Tab Settings, set Location to_ \\fs01-yourname\\sales_. Select a drive letter, choose "Update" for Action, and set Label as _Sales_.

10. In the Common Tab Settings, select "Run in logged-on user's security context", select "Item-level targeting", and click the Targeting Button.

11. 