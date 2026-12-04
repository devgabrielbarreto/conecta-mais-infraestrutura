# Kit de Acessibilidade Aberta (KAA) — Arquitetura Técnica e Proposta

Documentação técnica da arquitetura do **Kit de Acessibilidade Aberta (KAA)** desenvolvido no âmbito do projeto da **Conecta+**. A proposta combina software livre, hardware recondicionado e componentes eletrônicos de baixo custo para promover o acesso contínuo às tecnologias da informação, a autonomia e a cidadania digital de Pessoas com Deficiência (PCD) e pessoas em situação de vulnerabilidade socioeconômica.

---

## 1. Problema e Abordagem

O acesso contínuo a recursos de tecnologia assistiva por pessoas com deficiências múltiplas costuma esbarrar no custo elevado de periféricos comerciais importados e de licenças de software proprietário.

O **KAA** busca superar essa barreira por meio de uma solução modular, acessível e de fácil manutenção no Terceiro Setor, baseada em:
* Reaproveitamento de computadores doados ou recondicionados;
* Adoção de Software Livre e de Código Aberto (FOSS);
* Prototipagem com microcontroladores de baixo custo e acionadores mecânicos adaptados;
* Uso de webcams convencionais acopladas a softwares livres de rastreamento óptico/facial.

---

## 2. Pilares Técnicos da Solução

| Pilar | Tecnologias e Componentes | Público-Alvo Principal | Função na Estação Assistiva |
| :--- | :--- | :--- | :--- |
| **Software Livre (FOSS)** | Distribuições Linux, leitores de tela **Orca** (Linux) e **NVDA** (Windows), lupas virtuais e sintetizadores de voz | Pessoas com deficiência visual (cegueira ou baixa visão) | Leitura de tela, síntese de voz, ampliação e navegação em sistemas, materiais EAD e portais públicos |
| **Hardware Recondicionado e Acionadores DIY** | Computadores recondicionados, **Arduino**, **Raspberry Pi Pico** e botões industriais adaptados | Pessoas com limitações motoras ou dificuldade de coordenação fina | Substituição de mouses e teclados tradicionais por acionadores mecânicos de pressão sob medida via USB HID |
| **Rastreamento Óptico e Facial** | Webcams USB convencionais + softwares livres **OpenTrack** e **Camera Mouse** | Pessoas com severas restrições motoras nos membros superiores | Conversão de movimentos faciais, rotações de cabeça ou piscadas em comandos de cursor sem contato |

---

## 3. Detalhamento dos Componentes

### 3.1 Estações Base e Software Assistivo
* **Sistema Operacional e Acessibilidade:** estações configuradas com distribuições **Linux** otimizadas para hardware recondicionado, utilizando o **Orca** como leitor de tela no ambiente Linux (e mantendo o **NVDA** como referência de leitor de tela livre em ambientes Windows/compatíveis), além de lupas virtuais e recursos de acessibilidade digital alinhados à **LBI (Lei nº 13.146/2015)** e às diretrizes **WCAG 2.2**.
* **Cidadania Digital:** apoio ao uso seguro da internet, prevenção contra golpes e navegação em serviços digitais essenciais (como **Gov.br** e **CadÚnico**).

### 3.2 Acionadores Mecânicos DIY (Arduino / Raspberry Pi Pico)
* **Emulação USB HID:** botões industriais resistentes conectados a microcontroladores como **Arduino** (ex.: placas com suporte nativo a HID) ou **Raspberry Pi Pico** permitem enviar comandos de teclado ou clique/movimento de forma simples e robusta.
* **Redução de Custos:** a montagem com componentes acessíveis e hardware recondicionado viabiliza uma redução orçamentária expressiva (estimada em mais de 90% frente a periféricos assistivos proprietários equivalentes).

### 3.3 Rastreamento Óptico com Webcam Convencional
* **Baixo Custo:** dispensa sensores ópticos/infravermelhos proprietários caros ao aproveitar webcams USB comuns.
* **Interação Adaptada:** **OpenTrack** e **Camera Mouse** traduzem deslocamentos faciais ou de cabeça em movimentação do ponteiro, ampliando a autonomia de usuários com limitação motora severa.

---

## 4. Fluxo Técnico (Entrada Assistiva → Estação → Rede)

```mermaid
flowchart LR
    subgraph ENTRADA["1. Entrada Assistiva (Baixo Custo)"]
        direction TB
        BOTAO["Botão Mecânico DIY<br/>(Acionador de Pressão)"]
        MCU["Arduino HID /<br/>Raspberry Pi Pico"]
        CAM["Webcam USB<br/>Convencional"]
        BOTAO -->|"Sinal Digital (GPIO / GND)"| MCU
    end

    subgraph ESTACAO["2. Estação de Trabalho"]
        direction TB
        PC["PC Recondicionado<br/>(Linux)"]
        SW["Softwares Assistivos<br/>• Orca (Linux) / NVDA (Windows)<br/>• OpenTrack / Camera Mouse"]
        PC --- SW
    end

    subgraph REDE["3. Infraestrutura de Rede e Governança"]
        direction TB
        SWITCH["Switch Camada 2 (Cisco 2960)<br/>Porta Access: VLAN 20 (LABS)<br/>Fila QoS (Áudio / Vídeo Libras)"]
        ROTEADOR["Roteador de Borda (2911)<br/>Router-on-a-Stick (802.1Q)"]
        SERVICOS["VLAN 30 Servidores (RBAC / MFA / LGPD)<br/>e Portal EAD em Nuvem (WCAG 2.2)"]
        SWITCH -->|"Trunk 802.1Q"| ROTEADOR --> SERVICOS
    end

    MCU -->|"USB HID"| PC
    CAM -->|"Vídeo USB"| PC
    PC -->|"UTP Cat6 (192.168.20.0/24)"| SWITCH

```

---

## 5. Integração com Rede, Segurança (LGPD) e Evolução Futura

- **Segmentação e QoS:** a estação opera na VLAN 20 (LABS), com comutação em switch gerenciável e roteamento Router-on-a-Stick, enquanto políticas de QoS priorizam tráfego sensível a atraso (áudio/voz e vídeo para interpretação em Libras).
- **Proteção de Dados Sensíveis:** o acesso aos sistemas e dados sensíveis dos assistidos (como informações médicas e de deficiência) é resguardado por isolamento de rede, controle de acesso baseado em papéis (RBAC), autenticação multifator (MFA) e conformidade com a LGPD (Lei nº 13.709/2018).
- **Próximos Passos:** realização de testes de usabilidade e ergonomia com turmas ampliadas para avaliar a curva de aprendizado do KAA e expansão de módulos abertos voltados a diferentes necessidades de acessibilidade.