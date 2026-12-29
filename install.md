# PfSense in BOX 

-   Estudos e configurações sobre o pfsense

### Imagem

-   AMD64 Memstick USB (Netgate 1537, 1541, 4100, 4200, 5100, 6100, 7100, 8200, All Other Intel/AMD 64-bit)

-   Boot Pen Driver (balenaEtcher)

-   Verifique o tipo de boot EFI ou MBR

### Hardware FW-7535D da Lanner Electronics

-   Comunicar o FW-7535D com um computador

*   Identificar a porta serial do PC

    -   `sudo dmesg | grep tty`

    -   Ex.: `ttyUSB0` ou `ttyS0`

    -   No caso de um adaptador USB Serial verificar a necessidade de drivers

-   Acesso via porta serial

    -   Cabo serial RJ45 para DB9 (cuidado como tamanho e extensores do cabo serial. O teclado pode não funcionar como deveria)

    -   `screen /dev/ttyS0 115200, cs8, -ixon, -ixoff`

        -   Baud Rate: 115200
        -   Data Bits: 8
        -   Parity: None
        -   Stop Bits: 1
        -   Flow Control (Hardware e Software): None

*   Reiniciei o FW-7535D e o terminal do computador se comportará como um monitor mostrando as informações de inicialização do FW-7535D

    -   TAP: acessar a bios

    -   F11: escolher boot

-   Em caso de falha na inicialização no terminal

    -   Permissões: `ls -l /dev/ttyS*`

    -   Permission denied: `sudo chmod 666 /dev/ttyS0` 

    -   Group dialout: `sudo usermod -aG dialout $USER`


## Instalação do PfSense CE

[Instalação passo a passo da versão 2.8.0](https://ti-videotutoriais.blogspot.com/2025/06/pfsense-280-passo-passo-da-instalacao.html)

-   Opções avançadas
    -   habilitar repositórios CE
    -   habilitar console serial

*   Selecionar interface de rede ativa WAN

    -   A instalação precisa de conexão com a internet

-   Selecionar interface de rede LAN ou Skip

*   Instalação CE

-   Confirmar o disco e a formatação

*   Selecionar a versão (stable preferencial)

    -   Versões da comunidade CE

    -   Versões comerciais

-   **Finalizado a instalação**

    -   reboot
    -   Acesso GUI pelo IP definido
        -   usuário: admin
        -   senha: pfsense


# Anotações de configurações do PfSense 2.9.0

-   Rede das portas de sincronização e gerenciamento configurada somente com 4 IPs. Dos quais apenas 2 IPs são validos, pois os outros dois são IP da sub-rede e IP de broadcast

    -   SYNC: 10.0.0.0 - 10.0.0.3 / 30 (255.255.255.252)

    -   MGMT: 10.0.0.4 - 10.0.0.7 / 30 (255.255.255.252)



*   Habilita a sincronização (High Availability) primeiro no backup depois no principal

    -   XMLRPC Sync configura apenas no principal

    -   Após a habilitar o High Availability, agora as configurações são realizadas no host principal



-   Certificados

    -   Gera o CA (autoridade certificadora) e o certificado

        -   No certificado é definido os endereços de acesso

            -   FQDN or Hostname para nomes DNS
            -   IP Address para endereço de IP

        -   A CA e o certificado é automaticamente replicado no box backup 
        
            -   No backup precisa apenas indicar o certificado no campo SSl/TLS certificate no Advanced $\to$ Admin Access

        -   No Debian, para utilizar o certificado no chrome, chromium ou comandos do terminal:

            -   Copie o `.crt` para `/usr/local/share/ca-certificates/`

            -   Atualize com `sudo update-ca-certificates` para o restante do sistema operacional confiar no certificado


*   DNS

    -   Definição do DNS em General Setup

    -   Habilitar o Enable Forwarding Mode em Service -> DNS Resolver -> DNS Query Forwarding

        -   Isso habilita o firewall a utilizar os DNS configurado em General Setup ou via DHCP

        -   Ignora os Root Server (13 servidores raiz padrão da internet)


-   Data e Horário

    -   Configurar Timezone: América/Cuiabá 

    -   Configurar o servidor NTP de pesquisa


*   Configuração das VLANs sobre a Interface LAN

    -   Interface LAN configurado com  IPv4 Configuration Type = none

        -   Os IPs ficarão somente sobre as VLANs

    -   Interfaces $\to$ Assignments $\to$ VLANs

        -   Criar as VLANs na interface correspondente

    -   Interfaces $\to$ Assignments $\to$ Interface Assignments

        -   Adicionar as VLANs e configurar os endereços IPs

        -   A classe de IPs definidas aqui será distribuída no servidor DHCP.

