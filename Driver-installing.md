Download the driver for coding boards SFPTotal Plus and SFPTotal Mini:
https://sfptotal.io/download/Drivers/SFPTotal%20Driver.zip

1. Unzip archive with driver and certificate to new folder.
2. Start cmd.exe under Administrator permissions.
3. Go to new folder with unziped files using command "cd FOLDER_PATH".
4. Execute next commands to add SFPTotal certificate in Trusted Publishers:
	
	`.\cer\certmgr.exe -add .\cer\SFPTotalTeam.cer -s -r localMachine ROOT`

	`.\cer\certmgr.exe -add .\cer\SFPTotalTeam.cer -s -r localMachine TRUSTEDPUBLISHER`
	
5. Execute next command to add driver in system:
	
	`pnputil -i -a "SFPTotal Device.inf"`