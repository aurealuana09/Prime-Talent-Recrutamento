
# Prime Talent — Recrutamento e Seleção

## Projeto em Infraestrutura Computacional

## 1. Apresentação da empresa

A Prime Talent Recrutamento e Seleção é uma empresa fictícia especializada em divulgação de vagas, triagem de currículos, entrevistas, gestão de banco de talentos e consultoria em recursos humanos.

O projeto apresenta uma proposta de infraestrutura computacional destinada a atender às necessidades operacionais, tecnológicas e de segurança da informação da empresa.

## 2. Estrutura organizacional

A empresa possui uma matriz e duas filiais:

| Unidade | Colaboradores próprios |
|---|---:|
| Matriz — São Paulo | 42 |
| Filial — Campinas | 14 |
| Filial — Santos | 10 |
| Total de colaboradores próprios | 66 |
| Terceirizados de limpeza | 3 |
| **Total geral** | **69** |

### Setores da empresa

- Recursos Humanos;
- Recrutamento e Seleção;
- Comercial;
- Financeiro;
- Tecnologia da Informação;
- Recepção;
- Limpeza terceirizada.

A empresa funciona de segunda a sexta-feira, das 8h às 21h, adotando um modelo de trabalho híbrido com até três dias de trabalho remoto por semana.

## 3. Objetivo do projeto

Planejar uma infraestrutura computacional que contemple:

- Dimensionamento de equipamentos;
- Definição de sistemas operacionais;
- Planejamento de servidores e armazenamento;
- Conectividade entre matriz e filiais;
- Segurança da informação;
- Controle de acesso;
- Continuidade operacional;
- Monitoramento de temperatura da sala de servidores;
- Estimativa de investimentos.

## 4. Arquitetura e Organização de Computadores

O dimensionamento dos equipamentos considera três perfis de utilização.

| Perfil | Quantidade | RAM | Armazenamento |
|---|---:|---|---|
| Administrativo | 14 | 16 GB | SSD 512 GB |
| Operacional | 47 | 16 GB | SSD 1 TB |
| Especializado — TI | 5 | 32 GB | SSD 1 TB |
| **Total** | **66** | — | — |

### Infraestrutura prevista

- 66 notebooks corporativos;
- 26 monitores externos;
- 2 servidores;
- 1 nobreak central;
- Armazenamento em RAID 1 e RAID 10;
- Inventário de equipamentos;
- Comparativos técnicos;
- Planilhas de orçamento.

## 5. Sistemas Operacionais

A proposta contempla:

- Windows 11 Pro;
- Windows Server 2022 Standard;
- Microsoft 365 Business Premium;
- Active Directory;
- DNS;
- DHCP;
- Microsoft Defender;
- BitLocker;
- Sistemas corporativos ATS, CRM e ERP.

### Segurança e continuidade

- Controle de acesso por grupos;
- Permissões por setor;
- Princípio do menor privilégio;
- Firewall;
- VPN;
- Estratégia de backup 3-2-1;
- Retenção de backups por 30 dias;
- Retenção de logs por 90 dias;
- RPO de 24 horas;
- RTO de 4 horas.

## 6. Redes de Computadores

O planejamento de redes considera a comunicação segura entre as três unidades e o acesso remoto dos colaboradores.

| Unidade | Internet prevista |
|---|---|
| Matriz — São Paulo | 500 Mbps |
| Filial — Campinas | 200 Mbps |
| Filial — Santos | 200 Mbps |

### Tecnologias previstas

- Cabeamento estruturado Cat6;
- Rede Gigabit Ethernet;
- Switches;
- Access points;
- Firewall corporativo;
- VPN Site-to-Site;
- VPN para acesso remoto;
- Wi-Fi corporativo e de visitantes;
- Segmentação por VLANs.

### Segmentação lógica da matriz

| VLAN | Finalidade | Endereçamento |
|---|---|---|
| 10 | Usuários corporativos | 10.50.10.0/24 |
| 20 | Servidores | 10.50.20.0/24 |
| 30 | Tecnologia da Informação | 10.50.30.0/24 |
| 40 | Visitantes | 10.50.40.0/24 |
| 50 | Reserva para expansão IoT | 10.50.50.0/24 |

## 7. Internet das Coisas — IoT

Foi desenvolvido um protótipo de monitoramento de temperatura da sala de servidores, utilizando Arduino e a plataforma Tinkercad.

### Componentes

- Arduino Uno R3;
- Sensor TMP36;
- Protoboard;
- LED verde;
- LED amarelo;
- LED vermelho;
- Três resistores de 220 ohms;
- Fios jumper.

### Funcionamento

| Temperatura | Condição | Indicador |
|---|---|---|
| Abaixo de 28 °C | Normal | LED verde |
| De 28 °C a menos de 32 °C | Atenção | LED amarelo |
| A partir de 32 °C | Crítico | LED vermelho |

O sistema realiza a leitura da temperatura, apresenta os valores no Monitor Serial e aciona o indicador luminoso correspondente.

O protótipo foi desenvolvido em ambiente de simulação e funciona localmente.

## 8. Estimativa de investimento

| Categoria | Valor estimado |
|---|---:|
| Notebooks administrativos | R$ 77.000,00 |
| Notebooks operacionais | R$ 305.500,00 |
| Notebooks especializados | R$ 75.000,00 |
| Monitores | R$ 31.200,00 |
| Servidores | R$ 36.000,00 |
| Nobreak central | R$ 8.800,00 |
| Infraestrutura de redes | R$ 29.200,00 |
| **Total dos itens orçados** | **R$ 562.700,00** |

Os valores apresentados correspondem às estimativas acadêmicas registradas nas planilhas do projeto.

## 9. Mapa do repositório

| Diretório | Conteúdo |
|---|---|
| [Empresa](./Empresa) | Apresentação e estrutura organizacional |
| [Arquitetura Computacional](./Arquitetura_Computacional) | Equipamentos, inventários, comparativos e orçamentos |
| [Sistemas Operacionais](./Sistemas_Operacionais) | Sistemas, serviços, segurança e permissões |
| [Redes](./Redes) | Plantas, topologias, endereçamento e infraestrutura |
| [Internet das Coisas](./iot) | Código-fonte, circuito e documentação do protótipo |

Os materiais técnicos, planilhas, imagens, diagramas e códigos estão organizados nos respectivos diretórios.

### Download dos materiais

Para baixar o conteúdo completo do repositório:

1. Acesse a página principal do projeto.
2. Clique no botão **Code**.
3. Selecione **Download ZIP**.
4. Extraia os arquivos para consultar os materiais.

## 10. Links do projeto

### Repositório público

[![GitHub](https://img.shields.io/badge/GitHub-Repositório-181717?style=for-the-badge&logo=github)](https://github.com/aurealuana09/Prime-Talent-Recrutamento)

### Apresentação final

[![YouTube](https://img.shields.io/badge/YouTube-Apresentação_Final-FF0000?style=for-the-badge&logo=youtube)](https://youtu.be/98oFk94ymOA)

### Simulação IoT

[![Tinkercad](https://img.shields.io/badge/Tinkercad-Monitor_de_Temperatura-0696D7?style=for-the-badge)](https://www.tinkercad.com/things/hZCzg61Ey6S-prime-talent-monitor-de-temperatura?sharecode=3D_2157QUzoVGiqi_tOg5PbV1WZb8YD7TFAddsl8rN8)

## 11. Conclusão

O projeto integra conhecimentos de Arquitetura e Organização de Computadores, Sistemas Operacionais, Redes de Computadores e Internet das Coisas.

A proposta apresenta uma base de planejamento de infraestrutura computacional alinhada às necessidades da Prime Talent, considerando desempenho, conectividade, segurança, disponibilidade e possibilidades de expansão.

A implantação real dependeria de validações técnicas e financeiras complementares.

## 12. Privacidade e finalidade

Este repositório possui finalidade exclusivamente acadêmica.

A Prime Talent Recrutamento e Seleção é uma empresa fictícia. As informações apresentadas representam um cenário de planejamento e simulação.

Os dados de identificação acadêmica dos integrantes são mantidos exclusivamente na documentação de entrega.

---

**Prime Talent — Recrutamento e Seleção**

Projeto em Infraestrutura Computacional | 2026
