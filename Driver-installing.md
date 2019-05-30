Download the driver for coding boards SFPTotal Plus and SFPTotal Mini:
https://sfptotal.io/download/Drivers/SFPTotal%20Driver.zip

1. Unzip archive with driver and certificate to new folder.
2. Start `cmd.exe` under Administrator permissions.
3. Go to new folder with unzip files using command `cd %PATH`
4. Execute following commands to add SFPTotal certificate in Trusted Publishers:
	
	`.\cer\certmgr.exe -add .\cer\SFPTotalTeam.cer -s -r localMachine ROOT`

	`.\cer\certmgr.exe -add .\cer\SFPTotalTeam.cer -s -r localMachine TRUSTEDPUBLISHER`
	
5. Execute following command to import driver in the system:
	
	`pnputil -i -a "SFPTotal Device.inf"`