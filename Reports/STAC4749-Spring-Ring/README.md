# CTI Report: Grupo STAC4749 - Operação 'Spring Ring'

Este diretório contém a análise técnica detalhada da campanha **"Spring Ring"**, operada pelo grupo cibercriminoso **STAC4749** (também rastreado como **GOLD SOUVENIR**). A campanha se destaca pelo uso de engenharia social avançada (vishing) via Microsoft Teams, abuso de ferramentas "Living off the Land" (LotL) como Quick Assist e RemSupp, e a implantação final do **Ransomware Chaos**, tudo isso sem a exploração de nenhuma CVE (Zero CVEs). O ciclo completo do ataque, desde o contato inicial até a criptografia, ocorre em **menos de 17 horas**.

## Resumo da campanha

- **Motivação:** financeira, com vínculos de alta confiança a ex-integrantes dos grupos de ransomware BlackSuit e Royal, originados do sindicato Conti.
- **Vetor inicial:** contas externas do Microsoft Teams que se passam pela equipe de suporte de TI e induzem o usuário a conceder acesso remoto.
- **Escala:** mais de 100 organizações comprometidas entre fevereiro e junho de 2026, com concentração de cerca de 95% na América do Norte.
- **Impacto:** não há decodificador público para o Ransomware Chaos, o que torna a perda de dados irreversível sem backups isolados.

## Conteúdo do relatório

- Sumário executivo e medidas prioritárias de mitigação
- Perfil do ator de ameaça: identidade, origem, afiliação e personas utilizadas
- Avaliação de impacto e vitimologia (distribuição geográfica e setores)
- Análise técnica da cadeia de ataque, em 6 fases
- Mapeamento MITRE ATT&CK
- Análise de infraestrutura e comando e controle
- Estratégia de mitigação e ações defensivas
- Indicadores de Comprometimento (IoCs)
- Referências

## Arquivos

- [CTI Report Grupo STAC4749.pdf](<./CTI Report Grupo STAC4749.pdf>)

## Disclaimer

O conteúdo possui finalidade educacional e de desenvolvimento de competências em Cyber Threat Intelligence, com base em fontes públicas. Os indicadores devem ser validados antes de qualquer uso operacional.
