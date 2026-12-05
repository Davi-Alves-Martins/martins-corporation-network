# Martins Corporation: Infraestrutura de Rede Corporativa

> Matriz e Filial interligadas com **VLANs (802.1Q)**, **OSPF multi-área** e **eBGP**, com DHCP centralizado e serviços de DNS, HTTP e FTP.
> Projeto de Redes de Computadores desenvolvido no **Cisco Packet Tracer**.
> Documentação elaborada com apoio de IA; veja a [seção 14](#14-uso-de-ferramentas-de-ia).

---

## Sumário

1. [Sobre o projeto](#1-sobre-o-projeto)
2. [Requisitos atendidos](#2-requisitos-atendidos)
3. [Topologia](#3-topologia)
4. [Plano de endereçamento](#4-plano-de-endereçamento)
5. [VLANs](#5-vlans)
6. [Roteamento](#6-roteamento)
7. [Serviços de infraestrutura](#7-serviços-de-infraestrutura)
8. [Configurações completas](#8-configurações-completas)
9. [Roteiro de validação](#9-roteiro-de-validação)
10. [Roteiro de apresentação](#10-roteiro-de-apresentação)
11. [Perguntas prováveis da banca](#11-perguntas-prováveis-da-banca)
12. [Problemas encontrados e lições aprendidas](#12-problemas-encontrados-e-lições-aprendidas)
13. [Estrutura do repositório](#13-estrutura-do-repositório)
14. [Uso de ferramentas de IA](#14-uso-de-ferramentas-de-ia)
15. [Autores](#15-autores)

---

## 1. Sobre o projeto

A **Martins Corporation** é uma empresa fictícia com uma **Matriz** e uma **Filial externa**. A infraestrutura de rede precisa:

- separar os departamentos da empresa (Administrativo, Financeiro e TI) em redes lógicas isoladas;
- distribuir endereços IP automaticamente a partir de um ponto central;
- oferecer serviços internos: nomes de domínio corporativos (DNS), intranet (HTTP) e transferência de arquivos (FTP);
- interligar a Matriz à Filial, que pertence a um **sistema autônomo diferente**.

A Matriz opera no **AS 65001** e a Filial no **AS 65002**. Dentro da Matriz o roteamento é feito por **OSPF multi-área**, e entre os dois sistemas autônomos por **eBGP**.

> **Observação:** os blocos de IP, os domínios e os sistemas autônomos seguem o enunciado do trabalho. Se o bloco de IPs do seu grupo for diferente, mantenha a estrutura do plano de endereçamento e troque apenas os números.

---

## 2. Requisitos atendidos

| Requisito do enunciado | Como foi atendido |
|---|---|
| Pelo menos 3 VLANs departamentais | VLAN 10 (ADM), VLAN 20 (FINANCEIRO) e VLAN 30 (TI), na Matriz e na Filial |
| Trunking 802.1Q entre switches e roteadores | Trunks `R_CORE ↔ SW1_SEDE`, `SW1_SEDE ↔ SW2_SEDE` e `R_FILIAL ↔ SW1_FILIAL`, com router-on-a-stick |
| OSPF multi-área na infraestrutura principal | `R_CORE` é o ABR: Área 0 (backbone) e Área 1 (VLANs da Matriz) |
| eBGP entre AS 65001 (Matriz) e AS 65002 (Filial) | Sessão eBGP entre `R_BORDA` e `R_FILIAL` |
| Endereçamento IP estático nos servidores | Servidor com `10.10.0.10/24` fixo |
| DHCP centralizado para todas as VLANs e sub-redes | Seis pools no `R_BORDA` e `ip helper-address` em todas as subinterfaces |
| Servidor DNS interno com domínios corporativos | Registros `martins.local`, `intranet.martins.local` e `ftp.martins.local` |
| Serviços HTTP e FTP | Página corporativa no HTTP e usuário no FTP, ambos no servidor |

---

## 3. Topologia

![Topologia da rede](docs/topologia.png)


```mermaid
flowchart LR
    subgraph MATRIZ["Matriz - AS 65001"]
        CORE["R_CORE<br/>ABR - Areas 0 e 1"]
        BORDA["R_BORDA<br/>Borda - Area 0 e DHCP"]
        SRV["Servidor 10.10.0.10<br/>DNS - HTTP - FTP"]
        SW1["SW1_SEDE"]
        SW2["SW2_SEDE"]
        CORE ---|"Trunk VLANs 10,20,30"| SW1
        SW1 ---|"Trunk Fa0/4"| SW2
        CORE -.-|"Cabo reserva - shutdown"| SW2
        BORDA --- SRV
    end
    subgraph FILIAL["Filial - AS 65002"]
        RF["R_FILIAL"]
        SWF["SW1_FILIAL"]
        RF ---|"Trunk VLANs 10,20,30"| SWF
    end
    CORE ---|"10.0.0.0/30 - OSPF Area 0"| BORDA
    BORDA ---|"10.0.0.4/30 - eBGP"| RF
```

### 3.1 Equipamentos

| Equipamento | Modelo | Função |
|---|---|---|
| `R_CORE` | Roteador 2911 | Roteamento entre VLANs da Matriz (router-on-a-stick) e ABR do OSPF |
| `R_BORDA` | Roteador 2911 | Borda da Matriz: OSPF Área 0, eBGP com a Filial, servidor DHCP e gateway dos servidores |
| `R_FILIAL` | Roteador 2911 | Roteador da Filial, com eBGP e router-on-a-stick |
| `SW1_SEDE`, `SW2_SEDE` | Switch 2960-24TT | Acesso das VLANs da Matriz (um por andar) |
| `SW1_FILIAL` | Switch 2960-24TT | Acesso das VLANs da Filial |
| Servidor | Server-PT | DNS, HTTP e FTP |
| PCs | PC-PT | Hosts de cada VLAN, com IP por DHCP |

### 3.2 Conexões

| De | Porta | Para | Porta | Cabo | Função |
|---|---|---|---|---|---|
| `R_CORE` | Gi0/2 | `R_BORDA` | Gi0/2 | Cruzado | Link roteado `10.0.0.0/30` (OSPF) |
| `R_BORDA` | Gi0/1 | `R_FILIAL` | Gi0/0 | Cruzado | Link roteado `10.0.0.4/30` (eBGP) |
| `R_BORDA` | Gi0/0 | Servidor | F0/0 | Cruzado | LAN dos servidores |
| `R_CORE` | Gi0/0 | `SW1_SEDE` | Gi0/1 | Direto | **Trunk ativo** das VLANs da Matriz |
| `SW1_SEDE` | Fa0/4 | `SW2_SEDE` | Fa0/4 | Cruzado | Trunk entre os switches da Matriz |
| `R_CORE` | Gi0/1 | `SW2_SEDE` | Gi0/1 | Direto | **Cabo reserva** (`shutdown` nas duas pontas) |
| `R_FILIAL` | Gi0/1 | `SW1_FILIAL` | Gi0/1 | Direto | Trunk das VLANs da Filial |
| PCs | Fa0 | Switches | Fa0/x | Direto | Portas de acesso |

**Por que o cabo reserva fica desligado?** As VLANs 10, 20 e 30 existem nos dois switches da Matriz e chegam ao `R_CORE` por **um único trunk** (`Gi0/0`). Se o roteador recebesse as mesmas VLANs por dois cabos ao mesmo tempo, haveria duas interfaces na mesma sub-rede. O segundo cabo já está instalado e fica desligado como enlace de contingência.

---

## 4. Plano de endereçamento

### 4.1 Redes

| Rede | Sub-rede | Local |
|---|---|---|
| Link `R_CORE ↔ R_BORDA` | `10.0.0.0/30` | OSPF Área 0 |
| Link `R_BORDA ↔ R_FILIAL` | `10.0.0.4/30` | eBGP |
| Servidores | `10.10.0.0/24` | Matriz |
| VLAN 10 (ADM) | `10.10.10.0/24` | Matriz |
| VLAN 20 (FINANCEIRO) | `10.10.20.0/24` | Matriz |
| VLAN 30 (TI) | `10.10.30.0/24` | Matriz |
| VLAN 10 (ADM) | `10.20.110.0/24` | Filial |
| VLAN 20 (FINANCEIRO) | `10.20.120.0/24` | Filial |
| VLAN 30 (TI) | `10.20.130.0/24` | Filial |

### 4.2 Interfaces dos roteadores

**R_CORE** (router-id `1.1.1.1`)

| Interface | IP | Observação |
|---|---|---|
| Gi0/2 | `10.0.0.2/30` | Link para o `R_BORDA` |
| Gi0/0 | sem IP | Trunk para o `SW1_SEDE` |
| Gi0/0.10 | `10.10.10.1/24` | Gateway da VLAN 10 |
| Gi0/0.20 | `10.10.20.1/24` | Gateway da VLAN 20 |
| Gi0/0.30 | `10.10.30.1/24` | Gateway da VLAN 30 |
| Gi0/1 | sem IP | Cabo reserva, `shutdown` |

**R_BORDA** (router-id `2.2.2.2`)

| Interface | IP | Observação |
|---|---|---|
| Gi0/2 | `10.0.0.1/30` | Link para o `R_CORE` |
| Gi0/1 | `10.0.0.6/30` | Link eBGP para o `R_FILIAL` |
| Gi0/0 | `10.10.0.1/24` | Gateway da LAN dos servidores |

**R_FILIAL** (router-id `3.3.3.3`)

| Interface | IP | Observação |
|---|---|---|
| Gi0/0 | `10.0.0.5/30` | Link eBGP para o `R_BORDA` |
| Gi0/1 | sem IP | Trunk para o `SW1_FILIAL` |
| Gi0/1.10 | `10.20.110.1/24` | Gateway da VLAN 10 da Filial |
| Gi0/1.20 | `10.20.120.1/24` | Gateway da VLAN 20 da Filial |
| Gi0/1.30 | `10.20.130.1/24` | Gateway da VLAN 30 da Filial |

### 4.3 Servidor (IP estático)

| Campo | Valor |
|---|---|
| IP | `10.10.0.10` |
| Máscara | `255.255.255.0` |
| Gateway | `10.10.0.1` |
| DNS | `10.10.0.10` |

Os switches são equipamentos de camada 2 e não recebem IP de rede. Os PCs recebem IP por **DHCP**.

---

## 5. VLANs

| VLAN | Nome | Rede da Matriz | Rede da Filial |
|---|---|---|---|
| 10 | ADM | `10.10.10.0/24` | `10.20.110.0/24` |
| 20 | FINANCEIRO | `10.10.20.0/24` | `10.20.120.0/24` |
| 30 | TI | `10.10.30.0/24` | `10.20.130.0/24` |

- **Os números de VLAN se repetem** na Matriz e na Filial, o que é válido: a VLAN só existe **dentro de cada site**, e a etiqueta 802.1Q termina no roteador. Quem liga os dois sites são as **sub-redes** e o roteamento.
- **Router-on-a-stick:** um único cabo trunk leva as três VLANs ao roteador, que tem uma **subinterface** para cada uma (`encapsulation dot1Q <id>`).
- **VLANs estendidas na Matriz:** as VLANs existem nos dois switches da Matriz, e o trunk `Fa0/4` leva as três de um switch ao outro. Um PC da VLAN 10 no `SW1_SEDE` e outro no `SW2_SEDE` ficam na **mesma rede**.

---

## 6. Roteamento

### 6.1 OSPF (IGP): infraestrutura principal da Matriz

| Roteador | Router-id | Rede | Área |
|---|---|---|---|
| `R_CORE` | `1.1.1.1` | `10.0.0.0/30` | **0** (backbone) |
| `R_CORE` | `1.1.1.1` | `10.10.10.0/24`, `10.10.20.0/24` e `10.10.30.0/24` | **1** |
| `R_BORDA` | `2.2.2.2` | `10.0.0.0/30` e `10.10.0.0/24` | **0** |

- O `R_CORE` tem interfaces em duas áreas, portanto é o **ABR** (*Area Border Router*).
- O `R_BORDA` enxerga as VLANs da Matriz como rotas **inter-área** (`O IA`).
- `passive-interface default` com `no passive-interface Gi0/2`: o OSPF só conversa pelo link entre os roteadores, e não anuncia hellos para as VLANs.

### 6.2 eBGP (EGP): fronteira entre Matriz e Filial

| | `R_BORDA` | `R_FILIAL` |
|---|---|---|
| AS | 65001 | 65002 |
| Vizinho | `10.0.0.5` (AS 65002) | `10.0.0.6` (AS 65001) |
| Anuncia | `10.10.0.0`, `10.10.10.0`, `10.10.20.0` e `10.10.30.0` | `10.20.110.0`, `10.20.120.0` e `10.20.130.0` |

Como os dois ASes são **diferentes**, o `remote-as` do vizinho difere do AS local, e é isso que caracteriza o **eBGP**.

### 6.3 Rota padrão no R_CORE

O `R_CORE` só aprende por OSPF as redes da Matriz. Para alcançar os servidores e a Filial, ele usa uma **rota padrão estática** apontando para o `R_BORDA`:

```
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

### 6.4 O caminho de um pacote (o "Teste de Ouro")

PC TI da Matriz (`10.10.30.10`) acessando um PC TI da Filial (`10.20.130.10`):

1. O PC detecta que o destino é de **outra rede** e envia ao gateway `10.10.30.1`, a subinterface `Gi0/0.30` do `R_CORE`.
2. O `R_CORE` não conhece `10.20.130.0` e usa a **rota padrão** para o `R_BORDA` (`10.0.0.1`).
3. O `R_BORDA` aprendeu `10.20.130.0/24` por **eBGP** e encaminha ao `R_FILIAL` (`10.0.0.5`).
4. O `R_FILIAL` entrega pela subinterface `Gi0/1.30`, e o switch leva ao PC.
5. A resposta volta pelo mesmo caminho: o `R_FILIAL` aprendeu as redes da Matriz por BGP.

O `tracert` mostra: `10.10.30.1` → `10.0.0.1` → `10.0.0.5` → `10.20.130.10`.

---

## 7. Serviços de infraestrutura

### 7.1 DHCP centralizado (no `R_BORDA`)

Os seis pools ficam no `R_BORDA`. Os endereços `.1` a `.9` de cada rede são reservados (`excluded-address`) para gateways e equipamentos fixos.

| Pool | Rede | Gateway | DNS |
|---|---|---|---|
| ADM-SEDE | `10.10.10.0/24` | `10.10.10.1` | `10.10.0.10` |
| FINAN-SEDE | `10.10.20.0/24` | `10.10.20.1` | `10.10.0.10` |
| TI-SEDE | `10.10.30.0/24` | `10.10.30.1` | `10.10.0.10` |
| ADM-FILIAL | `10.20.110.0/24` | `10.20.110.1` | `10.10.0.10` |
| FINAN-FILIAL | `10.20.120.0/24` | `10.20.120.1` | `10.10.0.10` |
| TI-FILIAL | `10.20.130.0/24` | `10.20.130.1` | `10.10.0.10` |

O pedido DHCP de um PC é um **broadcast** e não atravessa o roteador. Por isso todas as subinterfaces têm `ip helper-address 10.10.0.1`, que transforma o broadcast em um pacote direcionado ao servidor DHCP.

> **Por que DHCP no roteador?** O `show ip dhcp binding` exigido no enunciado é um comando de roteador, e o Server-PT não tem linha de comando. Colocar o DHCP no `R_BORDA` mantém o serviço centralizado e permite validá-lo com o comando pedido.

### 7.2 DNS, HTTP e FTP (no servidor `10.10.0.10`)

| Serviço | Configuração |
|---|---|
| **DNS** | Registros A: `martins.local`, `intranet.martins.local` e `ftp.martins.local`, todos apontando para `10.10.0.10` |
| **HTTP** | `index.html` com a página corporativa da Martins Corporation |
| **FTP** | Usuário `admin` com permissões de leitura, escrita, exclusão, renomeação e listagem |
| **DHCP** | Desligado no servidor (o serviço roda no `R_BORDA`) |

---

## 8. Configurações completas

<details>
<summary><strong>R_CORE</strong></summary>

```
hostname R_CORE
no ip domain-lookup
line console 0
 logging synchronous
 exit

! Link com o R_BORDA (OSPF Área 0)
interface GigabitEthernet0/2
 description Link para R_BORDA
 ip address 10.0.0.2 255.255.255.252
 no shutdown

! Trunk para o SW1_SEDE (porta física sem IP)
interface GigabitEthernet0/0
 description Trunk para SW1_SEDE
 no ip address
 no shutdown

! Subinterfaces (router-on-a-stick, 802.1Q)
interface GigabitEthernet0/0.10
 description VLAN 10 - ADM
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
 ip helper-address 10.10.0.1
interface GigabitEthernet0/0.20
 description VLAN 20 - FINAN
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
 ip helper-address 10.10.0.1
interface GigabitEthernet0/0.30
 description VLAN 30 - TI
 encapsulation dot1Q 30
 ip address 10.10.30.1 255.255.255.0
 ip helper-address 10.10.0.1

! Cabo reserva para o SW2_SEDE
interface GigabitEthernet0/1
 description Cabo reserva SW2_SEDE
 shutdown

! Rota padrão para o R_BORDA
ip route 0.0.0.0 0.0.0.0 10.0.0.1

! OSPF multi-área: ABR entre Área 0 e Área 1
router ospf 1
 router-id 1.1.1.1
 passive-interface default
 no passive-interface GigabitEthernet0/2
 network 10.0.0.0 0.0.0.3 area 0
 network 10.10.10.0 0.0.0.255 area 1
 network 10.10.20.0 0.0.0.255 area 1
 network 10.10.30.0 0.0.0.255 area 1
```

</details>

<details>
<summary><strong>R_BORDA</strong></summary>

```
hostname R_BORDA
no ip domain-lookup
line console 0
 logging synchronous
 exit

interface GigabitEthernet0/2
 description Link para R_CORE
 ip address 10.0.0.1 255.255.255.252
 no shutdown
interface GigabitEthernet0/1
 description Link eBGP para R_FILIAL
 ip address 10.0.0.6 255.255.255.252
 no shutdown
interface GigabitEthernet0/0
 description LAN Servidores
 ip address 10.10.0.1 255.255.255.0
 no shutdown

! OSPF: Área 0
router ospf 1
 router-id 2.2.2.2
 passive-interface default
 no passive-interface GigabitEthernet0/2
 network 10.0.0.0 0.0.0.3 area 0
 network 10.10.0.0 0.0.0.255 area 0
 exit

! eBGP com a Filial (AS 65001 <-> AS 65002)
router bgp 65001
 bgp router-id 2.2.2.2
 neighbor 10.0.0.5 remote-as 65002
 network 10.10.0.0 mask 255.255.255.0
 network 10.10.10.0 mask 255.255.255.0
 network 10.10.20.0 mask 255.255.255.0
 network 10.10.30.0 mask 255.255.255.0
 exit

! DHCP centralizado
ip dhcp excluded-address 10.10.10.1 10.10.10.9
ip dhcp excluded-address 10.10.20.1 10.10.20.9
ip dhcp excluded-address 10.10.30.1 10.10.30.9
ip dhcp excluded-address 10.20.110.1 10.20.110.9
ip dhcp excluded-address 10.20.120.1 10.20.120.9
ip dhcp excluded-address 10.20.130.1 10.20.130.9

ip dhcp pool ADM-SEDE
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 10.10.0.10
ip dhcp pool FINAN-SEDE
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 10.10.0.10
ip dhcp pool TI-SEDE
 network 10.10.30.0 255.255.255.0
 default-router 10.10.30.1
 dns-server 10.10.0.10
ip dhcp pool ADM-FILIAL
 network 10.20.110.0 255.255.255.0
 default-router 10.20.110.1
 dns-server 10.10.0.10
ip dhcp pool FINAN-FILIAL
 network 10.20.120.0 255.255.255.0
 default-router 10.20.120.1
 dns-server 10.10.0.10
ip dhcp pool TI-FILIAL
 network 10.20.130.0 255.255.255.0
 default-router 10.20.130.1
 dns-server 10.10.0.10
```

</details>

<details>
<summary><strong>R_FILIAL</strong></summary>

```
hostname R_FILIAL
no ip domain-lookup
line console 0
 logging synchronous
 exit

interface GigabitEthernet0/0
 description Link eBGP para R_BORDA
 ip address 10.0.0.5 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description Trunk para SW1_FILIAL
 no ip address
 no shutdown
interface GigabitEthernet0/1.10
 description VLAN 10 - ADM
 encapsulation dot1Q 10
 ip address 10.20.110.1 255.255.255.0
 ip helper-address 10.10.0.1
interface GigabitEthernet0/1.20
 description VLAN 20 - FINAN
 encapsulation dot1Q 20
 ip address 10.20.120.1 255.255.255.0
 ip helper-address 10.10.0.1
interface GigabitEthernet0/1.30
 description VLAN 30 - TI
 encapsulation dot1Q 30
 ip address 10.20.130.1 255.255.255.0
 ip helper-address 10.10.0.1

! eBGP com a Matriz
router bgp 65002
 bgp router-id 3.3.3.3
 neighbor 10.0.0.6 remote-as 65001
 network 10.20.110.0 mask 255.255.255.0
 network 10.20.120.0 mask 255.255.255.0
 network 10.20.130.0 mask 255.255.255.0
```

</details>

<details>
<summary><strong>SW1_SEDE</strong></summary>

```
hostname SW1_SEDE
no ip domain-lookup

vlan 10
 name ADM
vlan 20
 name FINANCEIRO
vlan 30
 name TI

interface GigabitEthernet0/1
 description Trunk para R_CORE
 switchport mode trunk
interface FastEthernet0/4
 description Trunk para SW2_SEDE
 switchport mode trunk

interface FastEthernet0/1
 description PC-TI-1
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/2
 description PC-ADM-1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 description PC-FINAN-1
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary><strong>SW2_SEDE</strong></summary>

```
hostname SW2_SEDE
no ip domain-lookup

vlan 10
 name ADM
vlan 20
 name FINANCEIRO
vlan 30
 name TI

interface FastEthernet0/4
 description Trunk para SW1_SEDE
 switchport mode trunk

! Cabo reserva para o R_CORE
interface GigabitEthernet0/1
 description Cabo reserva R_CORE
 shutdown

interface FastEthernet0/1
 description PC-TI-2
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/2
 description PC-ADM-2
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/3
 description PC-FINAN-2
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary><strong>SW1_FILIAL</strong></summary>

```
hostname SW1_FILIAL
no ip domain-lookup

vlan 10
 name ADM
vlan 20
 name FINANCEIRO
vlan 30
 name TI

interface GigabitEthernet0/1
 description Trunk para R_FILIAL
 switchport mode trunk

interface FastEthernet0/1
 description PC-FILIAL-ADM-1
 switchport mode access
 switchport access vlan 10
interface FastEthernet0/2
 description PC-FILIAL-TI-1
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/3
 description PC-FILIAL-FINAN-1
 switchport mode access
 switchport access vlan 20
```

</details>

<details>
<summary><strong>Servidor (Server-PT)</strong></summary>

1. **Desktop > IP Configuration > Static:** `10.10.0.10` / `255.255.255.0` / gateway `10.10.0.1` / DNS `10.10.0.10`.
2. **Config > Services > DNS (On):** registros A `martins.local`, `intranet.martins.local` e `ftp.martins.local`, todos com `10.10.0.10`.
3. **Config > Services > HTTP (On):** editar o `index.html` com a página da Martins Corporation.
4. **Config > Services > FTP (On):** usuário `admin`, com todas as permissões.
5. **Config > Services > DHCP (Off).**

</details>

---

## 9. Roteiro de validação

Comandos exigidos na defesa, na ordem em que devem ser executados.

| Camada / Protocolo | Comando | Onde | O que explicar |
|---|---|---|---|
| Física / Interface | `show ip interface brief` | Os 3 roteadores | Interfaces e subinterfaces `up/up`, com os IPs de cada rede. No `R_CORE`, a `Gi0/1` fica `administratively down` por ser o cabo reserva |
| VLANs / Trunk | `show vlan brief` e `show interfaces trunk` | Os 3 switches | VLANs 10, 20 e 30 criadas, PCs na VLAN certa e trunks em `802.1q` |
| Roteamento interno | `show ip ospf neighbor` | `R_CORE` e `R_BORDA` | Adjacência em estado `FULL` entre `1.1.1.1` e `2.2.2.2` |
| Roteamento interno | `show ip route ospf` | `R_BORDA` | Rotas `O IA` das VLANs da Matriz, aprendidas do `R_CORE` (ABR) |
| Roteamento BGP | `show ip bgp` e `show ip bgp summary` | `R_BORDA` | Sessão eBGP estabelecida com o `10.0.0.5` (AS 65002) e as redes da Filial na tabela BGP |
| Roteamento BGP | `show ip route bgp` | `R_BORDA` e `R_FILIAL` | Rotas `B` aprendidas do outro AS |
| Serviço DHCP | `show ip dhcp binding` | `R_BORDA` | PCs de todas as VLANs, da Matriz e da Filial, com IP obtido dinamicamente |
| Resolução de nomes | `nslookup intranet.martins.local` | PC | Tradução do nome para `10.10.0.10` |
| Caminho e tráfego | `tracert 10.20.130.10` (PC) ou `traceroute` (roteador) | PC da Matriz | O "Teste de Ouro": os saltos `10.10.30.1`, `10.0.0.1`, `10.0.0.5` e o destino |

**Prints a salvar em `docs/prints/`:** um para cada comando acima, em ordem, para anexar ao relatório.

---

## 10. Roteiro de apresentação

Sugestão de fala, com tempo aproximado. Adapte às suas palavras.

### Abertura (1 min)
> "A Martins Corporation é uma empresa com uma matriz e uma filial. Nosso desafio foi projetar a rede que conecta as duas, separando os departamentos, distribuindo IPs automaticamente e oferecendo serviços internos. A matriz opera no AS 65001 e a filial no AS 65002."

### A topologia (2 min)
> "Na matriz temos dois switches, um por andar, ligados por um trunk, e um roteador de núcleo, o R_CORE. O R_BORDA faz a fronteira com a filial e conecta o servidor da empresa. A filial tem o R_FILIAL e um switch com os três departamentos."

Apontar no desenho: o trunk ativo, o cabo reserva desligado, os dois links `/30` entre roteadores.

### Camada 2: VLANs (2 min)
> "Criamos três VLANs: 10 para o Administrativo, 20 para o Financeiro e 30 para a TI. Cada uma tem a sua sub-rede. Os switches levam as VLANs ao roteador por um trunk 802.1Q, e o roteador tem uma subinterface para cada VLAN. Essa técnica se chama router-on-a-stick. O segundo cabo ao R_CORE é de reserva, e fica desligado para o roteador não receber a mesma VLAN por dois caminhos."

Demonstração: `show vlan brief` e `show interfaces trunk`.

### Roteamento interno: OSPF (2 min)
> "Dentro da matriz usamos OSPF multi-área. O R_CORE é o ABR: tem interface na área 0, o backbone, e na área 1, onde estão as VLANs. O R_BORDA fica na área 0. Colocamos passive-interface nas VLANs para o OSPF só conversar pelo link entre os roteadores."

Demonstração: `show ip ospf neighbor` (FULL) e `show ip route ospf` (rotas `O IA`).

### Roteamento externo: eBGP (2 min)
> "A matriz e a filial são sistemas autônomos diferentes, então usamos o eBGP. O R_BORDA, do AS 65001, e o R_FILIAL, do AS 65002, são vizinhos no link `10.0.0.4/30`. Cada lado anuncia as suas redes e aprende as do outro."

Demonstração: `show ip bgp summary`, `show ip bgp` e `show ip route bgp`.

### Serviços (2 min)
> "O DHCP é centralizado no R_BORDA, com um pool para cada VLAN, da matriz e da filial. Como o pedido DHCP é um broadcast, configuramos o ip helper-address nas subinterfaces para ele chegar ao servidor. O servidor tem IP estático e oferece DNS, HTTP e FTP, com os domínios martins.local, intranet.martins.local e ftp.martins.local."

Demonstração: `show ip dhcp binding`, `nslookup`, a página no navegador e o FTP.

### Teste de Ouro (1 min)
> "Para fechar, rastreamos o caminho de um PC da matriz até um PC da filial."

Demonstração: `tracert 10.20.130.10`. Explicar cada salto.

### Encerramento (30 s)
> "Concluímos uma rede segmentada, com roteamento dinâmico interno e externo, endereçamento automático e serviços corporativos, validada ponta a ponta."

---

## 11. Perguntas prováveis da banca

| Pergunta | Resposta |
|---|---|
| **O que é router-on-a-stick?** | Um único cabo trunk leva várias VLANs a um roteador, que tem uma subinterface por VLAN. O tráfego entre VLANs sobe ao roteador e volta pelo mesmo cabo |
| **Por que usar `encapsulation dot1Q`?** | É a configuração do padrão IEEE 802.1Q. O número é o ID da VLAN e precisa ser igual ao do switch |
| **O que é um ABR?** | Um roteador OSPF com interfaces em mais de uma área. Aqui é o `R_CORE`, entre a Área 0 e a Área 1 |
| **O que significa `O IA` na tabela?** | Rota OSPF **inter-área**, aprendida de uma área diferente da do roteador |
| **Por que `passive-interface`?** | Impede o OSPF de enviar hellos para as VLANs, onde não há roteadores. Reduz tráfego e é mais seguro |
| **Qual a diferença entre eBGP e iBGP?** | eBGP é entre ASes diferentes (aqui, 65001 e 65002). iBGP é entre roteadores do mesmo AS |
| **Por que links `/30`?** | Só há dois equipamentos em cada link, e a `/30` tem exatamente 2 IPs úteis |
| **Para que serve o `ip helper-address`?** | Converte o broadcast do pedido DHCP em um pacote direcionado ao servidor, que está em outra rede |
| **Por que o DHCP está no roteador?** | O Server-PT não tem CLI, e o `show ip dhcp binding` do enunciado é um comando de roteador. O serviço continua centralizado |
| **Por que há uma rota padrão no `R_CORE`?** | O `R_CORE` só conhece as redes da Matriz. A rota padrão envia o restante (servidores e Filial) ao `R_BORDA` |
| **Para que serve o cabo reserva?** | Enlace de contingência. Fica desligado para que as mesmas VLANs não cheguem ao `R_CORE` por dois caminhos |
| **Por que as VLANs da Filial têm o mesmo número das da Matriz?** | A VLAN é local a cada site. O que liga as redes são as sub-redes e o roteamento, e as sub-redes são diferentes |
| **O que é *native VLAN*?** | A VLAN cujo tráfego passa **sem tag** no trunk. Precisa ser igual nas duas pontas |
| **O que acontece se o trunk `R_CORE ↔ SW1_SEDE` cair?** | As VLANs perdem o gateway e deixam de se comunicar entre si e com o resto. O cabo reserva poderia ser ativado manualmente |

---

## 12. Problemas encontrados e lições aprendidas

| Problema | Causa | Solução |
|---|---|---|
| PC sem resposta do gateway | A `Gi0/1` do switch (para o roteador) não estava em modo trunk | `switchport mode trunk` na porta |
| PCs sem sair da rede | Faltava o *default gateway* nos PCs | Configurar o gateway ou usar DHCP |
| Roteador da Filial não via os PCs | Número da VLAN no switch diferente do `encapsulation dot1Q` da subinterface | Igualar os IDs nos dois lados |
| Comando `default-information originate always` recusado | Comando digitado dentro do `router bgp`, ou não suportado pela versão do simulador | Rota padrão estática no `R_CORE` |
| Comando `neighbor ... description` recusado | Não suportado no BGP do simulador | Omitir; não altera o funcionamento |
| Erro "Invalid IP for this subnet mask" | Uso do endereço de rede (`10.10.20.0`) como IP de um host | Usar um IP entre `.1` e `.254` |

**Regra que resume tudo:** o número da VLAN no switch e o `encapsulation dot1Q` no roteador precisam ser iguais, e o gateway de um PC é sempre o IP do roteador **na rede do próprio PC**.

---

## 13. Estrutura do repositório

```
.
├── README.md
├── docs/
│   ├── topologia.png
│   └── prints/              # prints de cada comando de validação
├── configs/
│   ├── R_CORE.txt
│   ├── R_BORDA.txt
│   ├── R_FILIAL.txt
│   ├── SW1_SEDE.txt
│   ├── SW2_SEDE.txt
│   └── SW1_FILIAL.txt
└── martins-corporation.pkt  # arquivo do Packet Tracer
```

### Como reproduzir
1. Abra `martins-corporation.pkt` no Cisco Packet Tracer.
2. Confira os cabos e as portas, conforme a seção [3.2](#32-conexões).
3. Aplique as configurações da seção [8](#8-configurações-completas) na ordem indicada.
4. Passe todos os PCs para **DHCP**.
5. Execute o [roteiro de validação](#9-roteiro-de-validação).

---

## 14. Uso de ferramentas de IA

Este projeto foi desenvolvido por **Davi Martins** com o apoio do **Claude**, assistente de IA da Anthropic. Para deixar claro o que coube a cada um:

**Realizado por Davi Martins**
- Montagem da topologia no Cisco Packet Tracer: equipamentos, cabos e portas.
- Aplicação dos comandos em cada roteador e switch.
- Configuração do servidor (DNS, HTTP e FTP) e dos PCs.
- Testes e resolução dos problemas com os comandos `show`, `ping` e `tracert`, como a porta de trunk sem configuração, a VLAN com número diferente do `encapsulation dot1Q` e os PCs sem gateway.
- Registro dos prints de validação.

**Realizado com o apoio do Claude (IA)**
- Explicação dos conceitos envolvidos: VLANs, trunk 802.1Q, router-on-a-stick, OSPF multi-área, eBGP e DHCP com `ip helper-address`.
- Sugestão do plano de endereçamento e dos conjuntos de comandos de configuração, que foram aplicados, testados e ajustados pelo autor.
- Apoio no diagnóstico dos erros, a partir das saídas dos comandos enviadas pelo autor.
- Redação dos desenhos da topologia e deste README, que foram revisados pelo autor.

O conteúdo foi revisado por Davi Martins, que se responsabiliza pelo projeto e consegue explicar cada configuração apresentada.

---

## 15. Autores

| Nome | Papel |
|---|---|
| Davi Martins | Autor do projeto: montagem, configuração, testes, validação e apresentação |
| Claude (IA, Anthropic) | Ferramenta de apoio: explicações conceituais, sugestão de configurações e redação da documentação |

**Disciplina:** Redes de Computadores
**Professor:** _Ricardo_
**Instituição:** _UniCEUB_
