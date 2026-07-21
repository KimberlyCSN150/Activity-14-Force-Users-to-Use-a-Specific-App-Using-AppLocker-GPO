# Activity 14: Force Users to Use a Specific App Using AppLocker GPO

Using an AppLocker GPO to block Internet Explorer on domain computers, effectively forcing use of Chrome.

## Setup
Client used for this lab: `XXWS2k22-SRV01`.

## Steps

### Create the GPO
- [ ] Log into the domain controller
- [ ] Tools → Group Policy Management
- [ ] Right-click Group Policy Objects → New → name it `Prevent Access to Internet Explorer GPO`
- [ ] Edit the GPO
- [ ] Expand Computer Configuration → Policies → Windows Settings → Security Settings → Application Control Policies → AppLocker
- [ ] Click AppLocker → Configure Rule Enforcement
- [ ] Under Executable rules, check **Configured**
- [ ] Apply and OK

### Create the rules
- [ ] Right-click Executable Rules → Create Default Rules (adds baseline rules so the OS keeps functioning)
- [ ] Right-click the open space → Create New Rule
- [ ] Choose **Deny**, leave the target as "Everyone"
- [ ] Choose rule type **Path**
- [ ] Browse and select `C:\Program Files\Internet Explorer\iexplore.exe`
- [ ] Finish and create the rule

### Enable the required service
- [ ] Navigate to Computer Configuration → Policies → Windows Settings → Security Settings → System Services
- [ ] Double-click **Application Identity**
- [ ] Check "Define this policy setting", set to **Automatic**
- [ ] Apply and OK (AppLocker rules won't enforce without this service running)
- [ ] Close the GPO editor

### Link the GPO
- [ ] Right-click `XYZ Computers` OU → Link an Existing GPO → select `Prevent Access to Internet Explorer GPO`
- [ ] Note: it must be linked to a computers OU, not a users OU

### Test
- [ ] Log into `XXWS2k22-SRV01` as any user from the Sales OU
- [ ] Run `gpupdate /force` (may need to run it twice)
- [ ] Restart and log back in
- [ ] Confirm Internet Explorer is blocked and Chrome still works

<img width="975" height="983" alt="image" src="https://github.com/user-attachments/assets/d33a0003-4841-4575-8e64-375c0cae4a41" />

<img width="975" height="986" alt="image" src="https://github.com/user-attachments/assets/92bc8e09-eb18-4630-b196-4dd2777848c1" />



