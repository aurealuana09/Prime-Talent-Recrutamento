
# Prime Talent — Recrutamento e Seleção

## Projeto em Infraestrutura Computacional

![Projeto Acadêmico](https://img.shields.io/badge/Projeto-Acadêmico-blue)
![UNINOVE](https://img.shields.io/badge/Instituição-UNINOVE-red)
![Semestre](https://img.shields.io/badge/Semestre-2026%2F2-green)

## 1. Informações acadêmicas

- **Instituição:** Universidade Nove de Julho — UNINOVE
- **Curso:** Bacharelado em Ciência da Computação
- **Turma:** 83
- **Semestre:** 2026/2
- **Professor:** Felipe Santos de Jesus

### Integrantes

| Nome | RA |
|---|---|
| Cauan Christe Silva | 2223102720 |
| Levi Santos Guimarães | 2223100933 |
| Luana Aurea dos Santos | 2223108552 |
| Nicollas Santos Conceição | 2222204549 |
| Pedro Henrique Ferreira Rolim | 2223109365 |
| Rayssa Sacramento Guerra | 2223106170 |

## 2. Sobre o projeto

Este projeto acadêmico apresenta o planejamento da infraestrutura computacional da Prime Talent Recrutamento e Seleção, empresa fictícia especializada em recrutamento, seleção de profissionais e consultoria em recursos humanos.

A proposta contempla uma matriz localizada em São Paulo e duas filiais, localizadas em Campinas e Santos, considerando as necessidades tecnológicas, operacionais e de segurança da informação da organização.

O projeto integra quatro disciplinas:

- Arquitetura e Organização de Computadores;
- Sistemas Operacionais;
- Redes de Computadores;
- Internet das Coisas (IoT).

## 3. Estrutura organizacional

| Unidade | Colaboradores próprios |
|---|---:|
| Matriz — São Paulo | 42 |
| Filial — Campinas | 14 |
| Filial — Santos | 10 |
| Total de colaboradores próprios | 66 |
| Profissionais terceirizados de limpeza | 3 |
| Total geral | 69 |

A empresa adota um modelo de trabalho híbrido, permitindo até três dias de trabalho remoto por semana.

Os 66 colaboradores próprios possuem notebooks corporativos, enquanto os três profissionais terceirizados de limpeza não necessitam de postos de informática.

## 4. Arquitetura Computacional

O planejamento de hardware considera três perfis de utilização, definidos de acordo com as necessidades de cada setor.

| Perfil | Quantidade | Memória RAM | Armazenamento |
|---|---:|---|---|
| Administrativo | 14 | 16 GB | SSD 512 GB |
| Operacional | 47 | 16 GB | SSD 1 TB |
| Especializado — TI | 5 | 32 GB | SSD 1 TB |
| Total | 66 | — | — |

A infraestrutura contempla:

- 66 notebooks corporativos;
- 26 monitores externos;
- 2 servidores;
- 1 nobreak central;
- Planejamento de armazenamento em RAID;
- Comparação de equipamentos;
- Inventário e estimativa de custos.

### Servidores

| Servidor | Finalidade | Armazenamento |
|---|---|---|
| SRV-AD01 | Active Directory, DNS, DHCP e arquivos | RAID 1 — 1 TB útil |
| SRV-APP01 | Aplicações, banco de dados, backup e monitoramento | RAID 10 — 4 TB úteis |

## 5. Sistemas Operacionais

A infraestrutura utiliza como referência:

- Windows 11 Pro;
- Windows Server 2022 Standard;
- Microsoft 365 Business Premium;
- Active Directory;
- DNS e DHCP;
- Microsoft Defender;
- BitLocker;
- Sistemas corporativos ATS, CRM e ERP.

O planejamento contempla a centralização de identidades, o gerenciamento de permissões, a proteção dos dados e o controle de acesso aos recursos corporativos.

### Segurança e continuidade

- Controle de acesso por grupos e setores;
- Princípio do menor privilégio;
- Firewall e VPN;
- Estratégia de backup 3-2-1;
- Retenção de backups por 30 dias;
- Retenção de logs por 90 dias;
- RPO de 24 horas;
- RTO de 4 horas.

## 6. Redes de Computadores

A infraestrutura de redes foi planejada para garantir conectividade, segmentação, segurança e comunicação entre as três unidades.

### Conectividade

| Unidade | Link de Internet previsto |
|---|---|
| Matriz — São Paulo | 500 Mbps |
| Filial — Campinas | 200 Mbps |
| Filial — Santos | 200 Mbps |

A proposta contempla:

- Cabeamento estruturado Cat6;
- Rede interna Gigabit Ethernet;
- Switches e access points;
- Firewall corporativo;
- VPN Site-to-Site;
- VPN para acesso remoto;
- Redes Wi-Fi corporativa e de visitantes;
- Segmentação lógica por VLANs.

### Segmentação de rede da matriz

| VLAN | Finalidade | Endereçamento |
|---|---|---|
| 10 | Usuários corporativos | 10.50.10.0/24 |
| 20 | Servidores | 10.50.20.0/24 |
| 30 | Tecnologia da Informação | 10.50.30.0/24 |
| 40 | Visitantes | 10.50.40.0/24 |
| 50 | Reserva para expansão IoT | 10.50.50.0/24 |

As plantas, topologias, planilhas de endereçamento e demais documentos técnicos estão organizados na pasta de Redes.

## 7. Internet das Coisas (IoT)

Foi desenvolvido um protótipo de monitoramento de temperatura para a sala de servidores, utilizando Arduino e simulação na plataforma Tinkercad.

O objetivo é demonstrar a identificação de condições de temperatura e a emissão de alertas visuais.

### Componentes utilizados

- Arduino Uno R3;
- Sensor de temperatura TMP36;
- Protoboard;
- LED verde;
- LED amarelo;
- LED vermelho;
- 3 resistores de 220 ohms;
- Fios jumper.

### Condições de funcionamento

| Temperatura | Condição | Indicador |
|---|---|---|
| Abaixo de 28 °C | Normal | LED verde |
| De 28 °C a menos de 32 °C | Atenção | LED amarelo |
| A partir de 32 °C | Crítico | LED vermelho |

O protótipo realiza a leitura da temperatura, apresenta os valores no Monitor Serial e aciona o LED correspondente à condição identificada.

A solução demonstrada funciona localmente, podendo servir como base para uma futura integração com a infraestrutura de rede.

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

Os valores representam estimativas acadêmicas dos itens contemplados nas planilhas, não correspondendo a um orçamento integral de implantação.

## 9. Organização do repositório

Os materiais foram organizados por disciplina para facilitar a consulta e a avaliação do projeto.

| Diretório | Conteúdo |
|---|---|
| [Arquitetura Computacional](./Arquitetura_Computacional) | Especificações, inventários, comparações e orçamentos de hardware |
| [Empresa](./Empresa) | Informações e estrutura organizacional da empresa |
| [Redes](./Redes) | Plantas, topologias, endereçamento e planejamento de redes |
| [Sistemas Operacionais](./Sistemas_Operacionais) | Sistemas, serviços, segurança e permissões |
| [Internet das Coisas](./iot) | Código-fonte, documentação e evidências do protótipo |

### Acesso aos arquivos

Os documentos, planilhas Excel, imagens, diagramas e códigos podem ser consultados nos respectivos diretórios.

Para baixar todos os materiais do projeto, selecione a opção **Code > Download ZIP** na página principal do repositório.

## 10. Links oficiais do projeto

### Repositório GitHub

[![GitHub](https://img.shields.io/badge/GitHub-Repositório_do_Projeto-181717?style=for-the-badge&logo=github)](https://github.com/aurealuana09/Prime-Talent-Recrutamento)

### Vídeo da apresentação final

[![YouTube](https://img.shields.io/badge/YouTube-Apresentação_Final-FF0000?style=for-the-badge&logo=youtube)](https://youtu.be/98oFk94ymOA)

### Simulação do projeto IoT

[![Tinkercad](https://img.shields.io/badge/Tinkercad-Monitor_de_Temperatura-0696D7?style=for-the-badge)](https://www.tinkercad.com/things/hZCzg61Ey6S-prime-talent-monitor-de-temperatura?sharecode=3D_2157QUzoVGiqi_tOg5PbV1WZb8YD7TFAddsl8rN8)

## 11. Conclusão

O desenvolvimento deste projeto possibilitou a integração dos conhecimentos adquiridos nas disciplinas de Arquitetura e Organização de Computadores, Sistemas Operacionais, Redes de Computadores e Internet das Coisas.

A proposta apresenta uma base de infraestrutura computacional alinhada às necessidades da Prime Talent Recrutamento e Seleção, considerando desempenho, conectividade, segurança, continuidade operacional e possibilidades de expansão.

O trabalho possui caráter acadêmico e contempla o planejamento da infraestrutura e a simulação do protótipo IoT. Uma implantação real dependeria de validações técnicas e financeiras complementares.

---

**Prime Talent — Recrutamento e Seleção**

Projeto acadêmico desenvolvido pelos estudantes de Ciência da Computação da Universidade Nove de Julho — UNINOVE.

São Paulo, 2026.
