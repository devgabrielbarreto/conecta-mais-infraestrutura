# Mapeamento de VLANs, Endereçamento IP e Arquitetura de Rede — Conecta+

Documentação técnica da rede lógica e física projetada para a **Conecta+** e simulada no **Cisco Packet Tracer** (`topologia-conecta-mais.pkt`), com representação visual em [`diagrama-topologia.png`](diagrama-topologia.png).

---

## 1. Visão Geral da Infraestrutura

A rede da **Conecta+** foi modelada sob o modelo **TCP/IP de 4 camadas** (com o modelo **OSI de 7 camadas** como referência diagnóstica), utilizando cabeamento estruturado **UTP Categoria 6**, pontos de acesso sem fio (`AccessPoint-PT`) e ativos gerenciáveis:

* **Roteador de Borda (`RT-BORDA` — Cisco 2911):** realiza a interconexão entre as VLANs via roteamento **Router-on-a-Stick (IEEE 802.1Q)** e o acesso aos serviços externos/nuvem.
* **Switch Central (`SW-CORE` — Cisco 2960-24TT):** switch gerenciável de Camada 2 responsável pela segmentação por **VLANs**, isolamento de tráfego e políticas de **Qualidade de Serviço (QoS)**.
* **Plano de Endereçamento:** bloco privado `192.168.0.0/16` (RFC 1918) subdividido em sub-redes com máscara `/24`.

---

## 2. Mapeamento de VLANs, Sub-redes e Portas

| VLAN | Nome | Sub-rede / Endereçamento | Portas no Switch (`SW-CORE`) | Função e Isolamento |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `default` | — | `Gig0/2` | VLAN padrão do switch |
| **10** | `ADMIN` | `192.168.10.0/24` (ex.: `PC Admin` em `192.168.10.10`) | `Fa0/1` – `Fa0/5` | Administração, gestão e serviço social |
| **20** | `LABS` | `192.168.20.0/24` (ex.: `PC-Instrutor` em `192.168.20.10`, `PC-Aluno 01` em `192.168.20.11`) | `Fa0/6` – `Fa0/15` | Laboratório de tecnologia assistiva e estações adaptadas (KAA) |
| **30** | `SERVIDORES` | `192.168.30.0/24` (`Servidor 1 - Web` em `192.168.30.10`, `Servidor 2 - BD` em `192.168.30.20`) | `Fa0/16` – `Fa0/20` | Servidores internos (Web e Banco de Dados), protegidos por controle de acesso e LGPD |
| **40** | `VISITANTES` | `192.168.40.0/24` (atribuição dinâmica via **DHCP**) | `Fa0/21` – `Fa0/24` | Rede Wi-Fi para familiares e acompanhantes, isolada da rede de servidores |

*(VLANs legadas padrão do switch como `1002` a `1005` permanecem inativas/padrão sem alocação de hosts.)*

---

## 3. Segurança, Segmentação e Serviços de Rede

* **Isolamento Lógico (LGPD):** a separação entre `VLAN 40 (VISITANTES)` e `VLAN 30 (SERVIDORES)` evita acessos não autorizados aos servidores e aos dados pessoais sensíveis dos assistidos, complementada por **RBAC**, **MFA**, criptografia (**AES-256**) e rotinas de backup.
* **DHCP na VLAN 40:** automatiza a entrega de endereços IP para smartphones e notebooks de visitantes sem exigir intervenção manual da equipe técnica.
* **Qualidade de Serviço (QoS):** prioriza pacotes de áudio e vídeo em tempo real (como videoaulas e interpretação em **Libras**) para manter baixa latência, bom *throughput* e alta disponibilidade nas atividades assistivas.

---

## 4. Principais Protocolos na Operação da Conecta+

| Protocolo | Camada | Aplicação Prática |
| :--- | :--- | :--- |
| **TCP** | Transporte | Entrega confiável e ordenada de materiais didáticos e relatórios |
| **UDP** | Transporte | Transmissão de áudio e vídeo ao vivo para interpretação em Libras |
| **IP (v4/v6)** | Internet | Endereçamento lógico e roteamento entre as redes internas e externas |
| **ARP** | Acesso à Rede | Mapeamento de endereços IP para endereços físicos MAC na rede local |
| **ICMP** | Internet | Verificação de conectividade e disponibilidade dos dispositivos (`ping`) |
| **HTTP/HTTPS** | Aplicação | Acesso ao Portal Educacional Acessível e plataforma EAD |
| **DHCP** | Aplicação | Distribuição dinâmica de IPs na rede Wi-Fi de visitantes |

---

## 5. Integração com Nuvem e IoT Assistiva

Além da rede local segmentada, a arquitetura integra:
* **Serviços em Nuvem:** acesso remoto a videoaulas e conteúdos adaptados via APIs leves;
* **IoT Assistiva (`ESP32` + `MQTT`):** sensores de vagas PCD, *beacons* de navegação sonora interna e sensores de conforto sensorial (iluminação e ruído) nos laboratórios.