# Conecta+ — Infraestrutura Computacional Inclusiva, Rede Segmentada e Tecnologia Assistiva

Projeto Integrado Multidisciplinar (**PIM III**) desenvolvido no curso Superior de Tecnologia em **Análise e Desenvolvimento de Sistemas (ADS) — UNIP EaD**, apresentando a arquitetura tecnológica, de redes e de governança da organização sem fins lucrativos **Conecta+** (empresa fictícia).

---

## 1. Visão Geral e Problema de Pesquisa

Pessoas com Deficiência (**PCD**) e pessoas em situação de vulnerabilidade socioeconômica enfrentam barreiras severas de acesso às Tecnologias da Informação devido ao **custo elevado de periféricos assistivos proprietários e licenças fechadas**.

A **Conecta+** responde a esse desafio por meio de uma infraestrutura computacional inclusiva, segura e sustentável, fundamentada em **software livre (FOSS)**, **hardware recondicionado**, **componentes de baixo custo** e **governança de dados**, atuando na formação tecnológica e na inclusão produtiva.

---

## 2. Os Três Eixos Estruturantes do Projeto

1. **Direitos Humanos, Cidadania Digital e Proteção de Dados Pessoais:**
   - Acessibilidade digital alinhada à **Lei Brasileira de Inclusão (LBI — Lei nº 13.146/2015)** e às diretrizes internacionais **WCAG 2.2** (*Perceptível, Operável, Compreensível e Robusto*);
   - Capacitação para cidadania digital e uso autônomo de serviços públicos (como **Gov.br** e **CadÚnico**);
   - Governança e privacidade em conformidade com a **LGPD (Lei nº 13.709/2018)**, aplicando minimização de dados, **RBAC**, **MFA**, criptografia **AES-256** e backups automatizados (`rsync` e `RAID 1`).

2. **Pesquisa, Tecnologia e Inovação — Kit de Acessibilidade Aberta (KAA):**
   - Substituição de soluções proprietárias caras por estações recondicionadas com **Linux**, leitores de tela gratuitos (**Orca** e **NVDA**), lupas virtuais, acionadores mecânicos DIY com **Arduino** e **Raspberry Pi Pico**, e rastreamento óptico/facial com webcams convencionais (**OpenTrack** e **Camera Mouse**);
   - Redução orçamentária superior a **90%** frente a periféricos assistivos importados equivalentes.

3. **Redes de Computadores e Sistemas Distribuídos:**
   - Arquitetura **TCP/IP de 4 camadas** simulada e validada no **Cisco Packet Tracer**, com segmentação em **4 VLANs (IEEE 802.1Q)**, roteamento **Router-on-a-Stick (ROAS)**, **Qualidade de Serviço (QoS)** para priorização de áudio e vídeo em **Libras**, e **DHCP** para visitantes;
   - Integração com **nuvem híbrida** (APIs leves para acesso remoto ao portal EAD) e **IoT Assistiva** baseada em **ESP32 + MQTT** (gestão de vagas PCD, *beacons* sonoros internos e conforto sensorial nos laboratórios).

---

## 3. Arquitetura Integrada da Solução

```mermaid
flowchart TB
    subgraph KAA["Estacao Assistiva - Kit de Acessibilidade Aberta (KAA)"]
        PERIF["Botao DIY (Arduino / Pico) + Webcam USB"]
        OS["PC Recondicionado Linux (Orca / NVDA / OpenTrack)"]
        PERIF --> OS
    end

    subgraph REDE["Nucleo de Rede - Cisco Packet Tracer"]
        SW["Switch Cisco 2960 (SW-CORE) - VLANs 10, 20, 30, 40 e QoS"]
        RT["Roteador Cisco 2911 (RT-BORDA) - Router-on-a-Stick 802.1Q"]
        SW <--> RT
    end

    subgraph SERVICOS["Servidores, Governanca e IoT Assistiva"]
        SRV["Servidores Internos Web e BD (RBAC / MFA / AES-256 / LGPD)"]
        IOT["IoT Assistiva (ESP32 + MQTT) - Vagas PCD, Audio e Conforto"]
        CLOUD["Portal Educacional EAD em Nuvem (WCAG 2.2)"]
    end

    OS --> SW
    SW --> SRV
    SW --> IOT
    RT --> CLOUD
```

---

## 4. Resumo da Segmentação de Rede (VLANs)

| VLAN | Nome | Sub-rede IP | Portas (`SW-CORE`) | Finalidade |
| :---: | :--- | :--- | :--- | :--- |
| **10** | `ADMIN` | `192.168.10.0/24` | `Fa0/1` – `Fa0/5` | Administração, gestão e serviço social |
| **20** | `LABS` | `192.168.20.0/24` | `Fa0/6` – `Fa0/15` | Laboratório de tecnologia assistiva e estações KAA |
| **30** | `SERVIDORES` | `192.168.30.0/24` | `Fa0/16` – `Fa0/20` | Servidores Web (`192.168.30.10`) e BD (`192.168.30.20`) |
| **40** | `VISITANTES` | `192.168.40.0/24` | `Fa0/21` – `Fa0/24` | Rede Wi-Fi de visitantes com atribuição via **DHCP** |

---

## 5. Estrutura do Repositório

```text
conecta-mais-infraestrutura/
├── README.md
├── docs/
│   └── PROJETO-PIM-III-CONECTA-MAIS.pdf
├── network/
│   ├── topologia-conecta-mais.pkt
│   ├── diagrama-topologia.png
│   └── mapeamento-vlans.md
└── hardware-acessibilidade/
    └── kaa-arquitetura.md
```

### Navegação Rápida
- **Documentação Acadêmica Completa:** [`docs/PROJETO-PIM-III-CONECTA-MAIS.pdf`](docs/PROJETO-PIM-III-CONECTA-MAIS.pdf)
- **Mapeamento de Rede, VLANs e Protocolos:** [`network/mapeamento-vlans.md`](network/mapeamento-vlans.md)
- **Simulação Cisco Packet Tracer:** [`network/topologia-conecta-mais.pkt`](network/topologia-conecta-mais.pkt)
- **Arquitetura do Kit de Acessibilidade Aberta (KAA):** [`hardware-acessibilidade/kaa-arquitetura.md`](hardware-acessibilidade/kaa-arquitetura.md)

---

## 6. Equipe e Orientação

- **Gabriel Oliveira Barreto** —  2635404
- **Julia Ye** —  2638613
- **Luciana Moreira Gonzaga** —  2637789
- **Thiago Henrique dos Santos** —  2634180
- **Orientação:** Prof. Anderson Passini
- **Instituição:** Universidade Paulista (UNIP EaD) — Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas (Campinas - SP, 2026)