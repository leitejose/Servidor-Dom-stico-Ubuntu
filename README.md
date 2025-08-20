![Servidor Doméstico]([https://res.cloudinary.com/dvqzo7snh/image/upload/v1755713745/T%C3%ADtulo_1_dulr2s.png](https://res.cloudinary.com/dvqzo7snh/image/upload/v1755710936/T%C3%ADtulo_ekg45y.png))

# Servidor Doméstico Ubuntu: Partilha de Ficheiros e VPN (Samba + WireGuard)

Este tutorial apresenta o passo a passo para implementar um servidor doméstico utilizando **Ubuntu Server**, com funcionalidades de **partilha de ficheiros (Samba)** e **acesso remoto seguro (WireGuard VPN)**. O objetivo é promover a aprendizagem prática de redes e administração de sistemas, simulando um ambiente corporativo em casa.

---

## **Índice**

1. [Pré-requisitos](#pré-requisitos)
2. [Instalação do Ubuntu Server](#instalação-do-ubuntu-server)
3. [Configuração de Rede](#configuração-de-rede)
4. [Instalação e Configuração do Samba](#instalação-e-configuração-do-samba)
5. [Criação de Usuários e Grupos](#criação-de-usuários-e-grupos)
6. [Instalação e Configuração do WireGuard](#instalação-e-configuração-do-wireguard)
7. [Acesso Remoto ao Servidor](#acesso-remoto-ao-servidor)
8. [Considerações Finais e Expansões](#considerações-finais-e-expansões)

---

## 1. Pré-requisitos

- **Computador antigo ou em desuso** para servidor.
- **Pendrive** para instalação (mínimo 4GB).
- **Rufus** para criar USB inicializável ([download aqui](https://rufus.ie/)).
- Acesso à **rede local** e, opcionalmente, à internet.
- Outro computador para acessar remotamente (Windows, Linux, macOS, Android).

---

## 2. Instalação do Ubuntu Server

1. **Baixe a ISO do Ubuntu Server**:  
   [https://ubuntu.com/download/server](https://ubuntu.com/download/server)

2. **Crie o pendrive bootável com Rufus**:
   - Abra o Rufus.
   - Selecione a ISO do Ubuntu Server e o pendrive.
   - Clique em "Iniciar" e aguarde.

3. **Instale o Ubuntu Server**:
   - Insira o pendrive no computador servidor.
   - Dê boot pelo pendrive.
   - Siga o assistente do Ubuntu. Recomenda-se definir IP fixo na instalação.

---

## 3. Configuração de Rede

- Após instalar, verifique se o servidor está acessível pela rede.
- Para definir IP fixo pós-instalação, edite `/etc/netplan/01-netcfg.yaml`:
  ```yaml
  network:
    version: 2
    ethernets:
      enpXsY:
        dhcp4: no
        addresses: [192.168.0.100/24] # Use um IP livre e genérico da sua rede
        gateway4: 192.168.0.1         # Gateway padrão da sua rede
        nameservers:
          addresses: [8.8.8.8, 8.8.4.4]
  ```
- Aplique com:
  ```bash
  sudo netplan apply
  ```
- Teste com:
  ```bash
  ping 192.168.0.100
  ```

---

## 4. Instalação e Configuração do Samba

### **Instalar o Samba**
```bash
sudo apt update
sudo apt install samba
```

### **Criar pasta para compartilhamento**
```bash
sudo mkdir -p /srv/samba/public
sudo chmod 777 /srv/samba/public
```

### **Configurar compartilhamento no Samba**
Edite `/etc/samba/smb.conf` e adicione:
```
[Public]
   path = /srv/samba/public
   browseable = yes
   writable = yes
   guest ok = no
   create mask = 0660
   directory mask = 0770
```

### **Crie usuários do Samba**
Adicione usuários do sistema e Samba:
```bash
sudo adduser usuario1
sudo smbpasswd -a usuario1
```
Repita para cada usuário desejado.

### **Reinicie o Samba**
```bash
sudo systemctl restart smbd
```

---

## 5. Criação de Usuários e Grupos

- **Criar grupo**:
  ```bash
  sudo groupadd grupo1
  ```
- **Adicionar usuário ao grupo**:
  ```bash
  sudo usermod -aG grupo1 usuario1
  ```
- **Definir permissões na pasta**:
  ```bash
  sudo chown :grupo1 /srv/samba/public
  sudo chmod 770 /srv/samba/public
  ```

---

## 6. Instalação e Configuração do WireGuard

### **Instale o WireGuard**
```bash
sudo apt install wireguard
```

### **Crie chaves do servidor**
```bash
wg genkey | tee server_private.key | wg pubkey > server_public.key
```

### **Configure o servidor WireGuard**
Crie `/etc/wireguard/wg0.conf`:
```
[Interface]
Address = 10.10.10.1/24
PrivateKey = <conteúdo de server_private.key>
ListenPort = 51820

# Exemplos de peers/clientes
#[Peer]
#PublicKey = <public_key_do_cliente>
#AllowedIPs = 10.10.10.2/32
```

### **Habilite e inicie o WireGuard**
```bash
sudo systemctl enable wg-quick@wg0
sudo systemctl start wg-quick@wg0
```

---

### **Configuração do Cliente WireGuard**
No cliente (Windows, Linux, Android):

1. Gere chaves:
   ```bash
   wg genkey | tee client_private.key | wg pubkey > client_public.key
   ```
2. Adicione o cliente ao servidor (`wg0.conf`):
   ```
   [Peer]
   PublicKey = <client_public.key>
   AllowedIPs = 10.10.10.2/32
   ```
3. Configure no cliente:
   ```
   [Interface]
   PrivateKey = <client_private.key>
   Address = 10.10.10.2/24

   [Peer]
   PublicKey = <server_public.key>
   Endpoint = <ip_publico_ou_dns_do_servidor>:51820
   AllowedIPs = 0.0.0.0/0
   PersistentKeepalive = 25
   ```

---

## 7. Acesso Remoto ao Servidor

- **Acesse o compartilhamento Samba no Windows:**  
  No Explorador de Arquivos, digite `\\192.168.0.100\Public` (substitua pelo IP do seu servidor), forneça usuário e senha.

- **Acesse via VPN WireGuard:**  
  Com WireGuard conectado, acesse normalmente como se estivesse na rede local.

---

## 8. Considerações Finais e Expansões

- **Gestão de usuários e grupos**: Crie diferentes grupos para organizar permissões (ex: família, convidados, etc).
- **Backup automático**: Use rsync, BorgBackup ou Nextcloud.
- **Servidor multimídia**: Instale Plex ou Jellyfin.
- **Cloud privada**: Implemente Nextcloud ou ownCloud.
- **Segurança**: Adote firewall (UFW, pfSense) e monitore acessos.
- **Automatização**: Use Ansible para configurar ou atualizar o servidor.

---

### **Dicas**

- Para que o servidor continue funcionando com a tampa do notebook fechada, configure o sistema para não suspender/desligar ao fechar (veja opções de energia).
- Sempre mantenha o sistema e os pacotes atualizados:
  ```bash
  sudo apt update && sudo apt upgrade
  ```

---

## **Referências**

- [Documentação Ubuntu Server](https://ubuntu.com/server/docs)
- [Guia Samba](https://wiki.samba.org/index.php/Main_Page)
- [WireGuard Documentation](https://www.wireguard.com/quickstart/)
- [Rufus](https://rufus.ie/)
