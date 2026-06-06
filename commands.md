# Azure & Git Command Reference

## Environment Setup (WSL)

- Enable WSL: `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
- Enable VM Platform: `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
- Install WSL: `wsl --install`
- Check WSL status: `wsl --status`

---

## Azure CLI Installation

- Update packages: `sudo apt update`
- Install prerequisites: `sudo apt install -y ca-certificates curl apt-transport-https lsb-release gnupg`
- Download Microsoft key: `curl -sL https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/microsoft.gpg`
- Add Microsoft repository: `echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ noble main" | sudo tee /etc/apt/sources.list.d/azure-cli.list`
- Install Azure CLI: `sudo apt install -y azure-cli`
- Verify installation: `az --version`

---

## Azure Login

- Login to Azure: `az login --use-device-code`
- List subscriptions: `az account list -o table`
- Set active subscription: `az account set --subscription <your-subscription-id>`

---

## Resource Groups

- Create: `az group create --name <resource-group-name> --location <location>`
- List: `az group list -o table`
- Delete: `az group delete --name <resource-group-name> --yes`
- List all resources inside: `az resource list --resource-group <resource-group-name> -o table`

---

## Virtual Machines

- Create VM: `az vm create --resource-group <resource-group-name> --name <vm-name> --image Ubuntu2204 --admin-username <username> --generate-ssh-keys --vnet-name <vnet-name> --subnet <subnet-name>`
- Start VM: `az vm start --resource-group <resource-group-name> --name <vm-name>`
- Deallocate VM (stop billing): `az vm deallocate --resource-group <resource-group-name> --name <vm-name>`
- Delete VM: `az vm delete --resource-group <resource-group-name> --name <vm-name> --yes`
- Get public IP: `az vm show --resource-group <resource-group-name> --name <vm-name> --show-details --query publicIps -o tsv`

---

## SSH & Linux

- SSH into VM: `ssh <username>@<public-ip>`
- Remove old SSH fingerprint: `ssh-keygen -f '/home/<username>/.ssh/known_hosts' -R '<ip>'`
- Exit SSH session: `exit`
- Check current user: `whoami`
- Switch to root: `sudo su`
- Create new user: `sudo adduser <username>`
- Give sudo access: `sudo usermod -aG sudo <username>`
- Switch to user: `su - <username>`
- Delete user: `sudo deluser <username>`
- Create directory: `sudo mkdir -p /var/www/<appname>`
- Give user ownership: `sudo chown -R <username>:<username> /var/www/<appname>`
- List all files: `ls -la`
- Show current path: `pwd`
- Go back one directory: `cd ..`
- Go to home directory: `cd ~`
- Open text editor: `nano <filename>`
- List all system users: `cat /etc/passwd`

---

## Networking

- Create VNet with subnet: `az network vnet create --resource-group <resource-group-name> --name <vnet-name> --address-prefix 10.0.0.0/16 --subnet-name <subnet-name> --subnet-prefix 10.0.0.0/24`
- Create additional subnet: `az network vnet subnet create --resource-group <resource-group-name> --vnet-name <vnet-name> --name <subnet-name> --address-prefix 10.0.1.0/24`
- Delete VNet: `az network vnet delete --resource-group <resource-group-name> --name <vnet-name>`
- List subnets: `az network vnet subnet list --resource-group <resource-group-name> --vnet-name <vnet-name> -o table`
- Create public IP: `az network public-ip create --name <ip-name> --resource-group <resource-group-name> --allocation-method Static --sku Standard`
- List public IPs: `az network public-ip list --resource-group <resource-group-name> -o table`

---

## Storage

- Register storage provider: `az provider register --namespace Microsoft.Storage`
- Check registration: `az provider show --namespace Microsoft.Storage --query registrationState`
- Create storage account: `az storage account create --name <storage-account-name> --resource-group <resource-group-name> --location <location> --sku Standard_LRS --kind StorageV2`
- Enable public blob access: `az storage account update --name <storage-account-name> --resource-group <resource-group-name> --allow-blob-public-access true`
- Get connection string: `az storage account show-connection-string --name <storage-account-name> --resource-group <resource-group-name>`
- Create blob container: `az storage container create --name <container-name> --account-name <storage-account-name>`
- Make container public: `az storage container set-permission --name <container-name> --account-name <storage-account-name> --public-access blob --auth-mode key`
- Upload blob file: `az storage blob upload --account-name <storage-account-name> --container-name <container-name> --name <filename> --file <filename> --auth-mode login`
- Create file share: `az storage share create --name <share-name> --account-name <storage-account-name>`
- List file shares: `az storage share list --account-name <storage-account-name> -o table`
- Upload to file share: `az storage file upload --share-name <share-name> --account-name <storage-account-name> --source <filename>`
- List files in share: `az storage file list --share-name <share-name> --account-name <storage-account-name> -o table`
- Create table storage: `az storage table create --name <table-name> --account-name <storage-account-name>`
- Create queue storage: `az storage queue create --name <queue-name> --account-name <storage-account-name>`

---

## IAM & RBAC

- List Entra ID users: `az ad user list -o table`
- Create user: `az ad user create --display-name "<name>" --user-principal-name <user>@<your-domain> --password "<password>" --force-change-password-next-sign-in false`
- Delete user: `az ad user delete --id <user>@<your-domain>`
- Assign role at subscription level: `az role assignment create --role "Reader" --assignee <user>@<your-domain> --scope /subscriptions/<your-subscription-id>`
- Assign role at resource group level: `az role assignment create --role "Reader" --assignee <user>@<your-domain> --scope /subscriptions/<your-subscription-id>/resourceGroups/<resource-group-name>`
- Assign role at resource level: `az role assignment create --role "Reader" --assignee <user>@<your-domain> --scope /subscriptions/<your-subscription-id>/resourceGroups/<resource-group-name>/providers/Microsoft.Storage/storageAccounts/<storage-account-name>`
- List role assignments: `az role assignment list --assignee <user>@<your-domain> -o table`
- Delete role assignment: `az role assignment delete --assignee <user>@<your-domain> --scope <scope>`

---

## Git & GitHub

- Check Git version: `git --version`
- Show Git config: `git config --list`
- Clone repository: `git clone <repository-url>`
- Navigate into repo: `cd <repository-name>`
- Stage all changes: `git add .`
- Stage specific file: `git add <filename>`
- Commit changes: `git commit -m "your message"`
- Push to GitHub: `git push`
- Pull from GitHub: `git pull`
- Check repo status: `git status`
- List branches: `git branch`
- Create and switch to new branch: `git checkout -b <branch-name>`
- Switch to main branch: `git checkout main`
- Merge branch: `git merge <branch-name>`
- Delete branch: `git branch -d <branch-name>`
- View commit history: `git log`
