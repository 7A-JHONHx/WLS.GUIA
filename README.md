# WLS.GUIA
WSL 2 INSTALL

### Tutorial oficial:
https://docs.microsoft.com/en-us/windows/wsl/install-win10

### Passo 1 (Administrador do PowerShell):
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

### Passo 2 (Administrador do PowerShell):
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

### Passo 3
REINICIE O COMPUTADOR

### Passo 4 (Baixe o pacote de atualização do kernel Linux):
https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi

### Passo 5 (Administrador do PowerShell):
wsl --definir-versão-padrão 2

### Passo 7 (Instalar o docker):
Tutorial: https://docs.docker.com/docker-for-windows/install/
