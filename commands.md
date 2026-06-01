# Azure CLI command
Day 1 : Environment set-up
To update your application - sudo apt update
To install Azure CLI - sudo apt install -y azure-cli
verify installation - az --version
login to azure - --use-device-code

Day 2: Resource Groups 
Create Resource group - az group create --name (name of your resource group) --location southafricanorth
delete Resource group - az group delete --name (name of your resource group) --yes
list Resource groups - az group list -o tables

Day 3: Virtual machines
create a VM - az vm create --resource-group (name of your resource group) --name vm (name of your vm) --image ubuntu2204 --admin-username (name of your username) --generate-ssh-keys
deallocate VM - az vm deallocate --resource-group (name of your resource group) --name (name of your vm) 
restart VM - az vm start --resource-group (name of your resource group) --name (name of your vm)
get vm public ip for ssh- az vm show --resource-group (name of your resource group)  --name (name of your vm) --show-details --query publicip -o tsv
ssh into vm - ssh arthur@<PUBLICIP> 
