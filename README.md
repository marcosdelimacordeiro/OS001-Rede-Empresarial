# OS001 – Rede Empresarial de Pequeno Porte

## Apresentação

Projeto prático de infraestrutura de uma rede empresarial de pequeno porte, composta por dez computadores distribuídos entre os setores Administrativo (ADM), Financeiro (FIN) e Tecnologia da Informação (TI) da empresa fictícia TechSolutions.

O laboratório foi desenvolvido no Cisco Packet Tracer, com simulações de situações comuns no cotidiano de uma equipe de suporte e infraestrutura de TI.

## Objetivo

Aprender na prática a montagem da topologia, a configuração dos equipamentos de rede e os procedimentos de diagnóstico e resolução de falhas de conectividade.

## Tecnologias utilizadas

- Cisco Packet Tracer e Cisco IOS
- 1 roteador Cisco 2901 (R1)
- 2 switches Cisco 2960 (SW1 e SW2)
- 10 computadores simulados (PC-PT)
- Ethernet, TCP/IP, IPv4, ARP, DHCP e ICMP
- CDP e troubleshooting de redes

## Topologia da rede

![Topologia da rede empresarial](evidencias/01-Topologia.png)

O roteador R1 está conectado ao SW1, que possui um enlace com o SW2. Os computadores estão distribuídos entre os dois switches. Nesta etapa, todos os setores compartilham a mesma sub-rede e a VLAN 1.

## Endereçamento IPv4

| Parâmetro | Configuração |
| --- | --- |
| Rede | 192.168.10.0/24 |
| Máscara | 255.255.255.0 |
| Gateway (R1) | 192.168.10.1 |
| Gerenciamento SW1 | 192.168.10.2 |
| Gerenciamento SW2 | 192.168.10.3 |
| Faixa excluída do DHCP | 192.168.10.1–192.168.10.39 |
| Faixa disponível para DHCP | 192.168.10.40–192.168.10.254 |
| Broadcast | 192.168.10.255 |

## Implementações realizadas

- Montagem da topologia e conexão dos equipamentos.
- Configuração do endereçamento IPv4 do roteador e dos switches.
- Configuração do pool DHCP no roteador R1.
- Configuração automática de IPv4 nos computadores.
- Análise das tabelas MAC e do estado das interfaces dos switches.
- Observação do processo DORA (Discover, Offer, Request e Acknowledge).
- Testes de conectividade e simulação de falhas de rede.

## Troubleshooting – Chamados técnicos

| Chamado | Problema simulado | Solução aplicada | Status |
| --- | --- | --- | --- |
| 001 | Configuração IPv4 incorreta | Correção do endereçamento | Resolvido |
| 002 | Falha na obtenção de IP (APIPA) | Renovação da concessão DHCP | Resolvido |
| 003 | Cabo desconectado no ADM-03 | Reconexão do cabo | Resolvido |
| 004 | Enlace interrompido entre SW1 e SW2 | Reconexão do enlace | Resolvido |
| 005 | Serviço DHCP desativado | Reativação do serviço no R1 e solicitação de concessão | Resolvido |

### Comandos praticados

**Cisco IOS:**

```text
show running-config
show ip dhcp pool
show ip dhcp binding
show interfaces status
show mac address-table
show cdp neighbors
```

**Computadores simulados:**

```text
ipconfig /all
ipconfig /release
ipconfig /renew
ping
```

## Documentação técnica

- [Plano de endereçamento IPv4](documentacao/Plano_Enderecamento.pdf)
- [Relatório técnico OS001](documentacao/Relatorio_Tecnico_OS001.pdf)
- [Relatório dos cinco chamados técnicos](documentacao/Relatorio_Chamados.pdf)

## Evidências

- [Configuração DHCP](evidencias/02-Configuracao-DHCP.png)
- [Concessões DHCP](evidencias/03-Concessoes-DHCP.png)
- [Tabela MAC SW1](evidencias/04-Tabela-MAC-SW1.png)
- [Tabela MAC SW2](evidencias/05-Tabela-MAC-SW2.png)
- [Interfaces SW1](evidencias/06-Interfaces-SW1.png)
- [Interfaces SW2](evidencias/07-Interfaces-SW2.png)
- [Testes de conectividade](evidencias/08-Teste-Conectividade.png)
- [Pasta de evidências, incluindo o processo DORA](evidencias/)

## Arquivos do laboratório

- [Rede empresarial (.pkt)](packet-tracer/OS001_Rede_Empresarial.pkt)
- [Laboratório de troubleshooting (.pkt)](packet-tracer/OS001_Troubleshooting.pkt)

Para explorar o projeto, abra os arquivos no Cisco Packet Tracer.

## Conhecimentos adquiridos

Durante o projeto, desenvolvi conhecimentos práticos de configuração de roteadores e switches Cisco, endereçamento IPv4, configuração de pools DHCP, análise de interfaces, testes de conectividade e resolução de problemas de rede. Também pratiquei a documentação técnica dos atendimentos realizados.

## Próximas etapas

Como evolução do laboratório, pretendo implementar VLANs por setor, enlaces trunk e roteamento entre VLANs. Essas funcionalidades não fazem parte da implementação atual.

## Autor

Marcos de Lima Cordeiro — Bacharel em Engenharia da Computação.

Projeto educacional realizado em ambiente simulado, com orientação prática e auxílio de inteligência artificial na revisão e organização da documentação. Não representa uma implantação em ambiente de produção.
