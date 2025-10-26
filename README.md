# Atividade 1: Simulação de Rede Hierárquica no Cisco Packet Tracer

## 📄 Visão Geral

Este repositório contém a simulação da Atividade 1, que demonstra uma topologia de rede segmentada e funcional, configurada no Cisco Packet Tracer (v9.0).

O foco desta atividade é a interconexão de diferentes segmentos (servidores, redes locais, wireless) utilizando **Roteamento Estático** no núcleo central (R1, R2, R3, R4) e **DHCP** para a alocação automática de IPs nas redes de acesso.

---

## 🛠️ Conteúdo do Repositório

| Arquivo | Descrição | Requisito |
| :--- | :--- | :--- |
| `atividade1_topologia_final.pkt` | Arquivo principal da simulação. | Cisco Packet Tracer v9.0+ |

---

## 🌐 Configuração da Rede e Segmentação

A topologia está dividida em segmentos principais com endereçamento prefixado:

1.  **Rede de Servidores (Azul):** `200.0.0.0 / 27` (Máscara: `255.255.255.224`)
2.  **Rede Interna (Rosa/Laranja):** `172.16.0.0 / 26` (Máscara: `255.255.255.192`)
3.  **Rede Wireless (Verde):** `192.168.0.0 / 26` (Máscara: `255.255.255.192`)
4.  **Core de Roteamento (Amarelo):** Links seriais Ponto-a-Ponto usando prefixos `/30` (`255.255.255.252`).

### 🔒 Segurança da Rede Wireless (Rede Verde)

O acesso à Rede Wireless (WRT300N) está protegido por uma senha de segurança:

* **Senha:** `ab12345678`

### Roteamento Estático Detalhado (Redes de Destino)

O Roteamento Estático foi configurado em todos os roteadores do *Core* (`R1`, `R2`, `R3`, `R4`). Cada roteador foi configurado com rotas específicas para as **Redes de Destino** (redes que não estão diretamente ligadas a nenhuma de suas interfaces).

#### **Exemplo Detalhado das Rotas Estáticas no Roteador R1:**

| Rede de Destino | Máscara | Próximo Salto (Next Hop) | Detalhe da Saída (R1) |
| :---: | :---: | :---: | :---: |
| `11.0.0.0` | `255.255.255.252` | `10.0.0.2` | Via R2 - SERIAL 0/1/0 |
| `12.0.0.0` | `255.255.255.252` | `13.0.0.2` | Via R3 - SERIAL 0/1/1 |
| `172.16.0.0` | `255.255.255.192` | `13.0.0.2` | Via R3 - SERIAL 0/1/1 |
| `192.168.0.0` | `255.255.255.192` | `13.0.0.2` (Prioritária) | Via R3 - SERIAL 0/1/1 |
| `192.168.0.0` | `255.255.255.192` | `10.0.0.2` (Secundária) | Via R2 - SERIAL 0/1/0 |

#### **Resumo das Rotas Estáticas nos Outros Roteadores:**

* **R2:** Possui rotas para a Rede de Servidores (`200.0.0.0`) via R1 (`10.0.0.1`) e para as redes de acesso (`172.16.0.0` e `192.168.0.0`) via R4 (`11.0.0.1`), além de rotas de interconexão.
* **R3:** Possui rotas para a Rede de Servidores (`200.0.0.0`) via R1 (`13.0.0.1`) e para a Rede Wireless (`192.168.0.0`) via R4 (`12.0.0.2`).
* **R4:** Possui rotas para a Rede de Servidores (`200.0.0.0`) via R2 (`11.0.0.2`) e rotas para a Rede Interna (`172.16.0.0`) via R3 (`12.0.0.1`). O R4 utiliza caminhos redundantes para a Rede de Servidores através de R2 e R3.

---

## ✅ Como Validar a Conectividade

Para verificar se a rede está 100% funcional após abrir o arquivo `.pkt`:

1.  **Teste DHCP:** Verifique se PCs e Laptops obtiveram o endereço IP, Máscara e Gateway automaticamente.
2.  **Teste de Ping (Extremo a Extremo):** Envie um pacote de teste do **Laptop3** (Rede Verde) para o **Server-PT Google** (`200.0.0.2`).

```bash
# Teste de Ping
ping 200.0.0.2

# Saída esperada (Sucesso indica que todas as rotas estáticas funcionam)
Reply from 200.0.0.2: bytes=32 time=XXms TTL=XXX