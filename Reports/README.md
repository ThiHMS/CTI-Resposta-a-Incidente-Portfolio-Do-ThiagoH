# CTI Report: CVE-2026-142748 (NemesIIS) - RCE pré-autenticação em ASP.NET/IIS

Este diretório contém a análise de Cyber Threat Intelligence da **CVE-2026-142748**, apelidada de **NemesIIS**: uma vulnerabilidade crítica (CVSS 3.1 de 9.8) de execução remota de código no pipeline de compilação em tempo de execução do ASP.NET, no Microsoft .NET Framework. Um invasor não autenticado pode executar código em um servidor IIS com ASP.NET habilitado por meio de uma única requisição HTTP forjada. A Microsoft publicou as correções em 08/12/2026, e a falha já é explorada ativamente (consta no catálogo CISA KEV desde 09/12/2026).

## Conteúdo do relatório

- Sumário executivo e medidas prioritárias de mitigação
- Detalhes da vulnerabilidade, métricas CVSS e linha do tempo
- Produtos afetados, exposição e matriz de atualizações (KBs e builds corrigidas)
- Análise técnica: causa raiz, condições de exploração e cadeia de ataque observada
- Mapeamento MITRE ATT&CK
- Infraestrutura observada
- Estratégia de mitigação, detecção e caça a ameaças
- Indicadores de Comprometimento (IoCs)

## Arquivos

- [CTI Report CVE-2026-142748.pdf](<./CTI Report CVE-2026-142748.pdf>)

## Disclaimer

O conteúdo possui finalidade educacional e de desenvolvimento de competências em Cyber Threat Intelligence, com base em fontes públicas. Os indicadores devem ser validados antes de qualquer uso operacional.
