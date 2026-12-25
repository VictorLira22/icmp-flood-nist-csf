# Relatório de incidente com o NIST CSF: ICMP Flood

Exercício prático do **Google Cybersecurity Certificate**. A atividade utiliza um cenário fictício de um ataque à rede de uma empresa de multimídia. Este projeto é um exercício de estudo, não um incidente real.

**Autor:** Victor Lira de Morais

## Cenário

Você atua como analista de segurança cibernética em uma empresa de multimídia que oferece serviços de Web design, design gráfico e soluções de marketing de mídia social para pequenas empresas.

A organização sofreu um ataque de negação de serviço (DoS) causado por uma enxurrada de pacotes ICMP. Durante aproximadamente duas horas, os serviços da rede interna pararam de responder e os usuários não conseguiram acessar os recursos da rede.

A investigação identificou que o ataque foi enviado por meio de um firewall que não estava configurado. Para lidar com o incidente, a equipe bloqueou a entrada de pacotes ICMP, interrompeu temporariamente os serviços de rede não críticos e restaurou os serviços críticos. Depois, implementou regras para limitar a taxa de pacotes ICMP, verificar endereços IP de origem, monitorar padrões de tráfego e filtrar tráfego suspeito com IDS/IPS.

## Escopo

Análise do incidente de ICMP Flood e das medidas de segurança relacionadas à rede interna, ao firewall, ao tráfego ICMP e às ferramentas de monitoramento e detecção.

## Metas

Analisar o incidente com base nas cinco funções do NIST Cybersecurity Framework (CSF) — Identificar, Proteger, Detectar, Responder e Recuperar — e propor medidas para fortalecer a segurança da rede e reduzir os impactos de incidentes semelhantes.

## Método

1. Revisar o cenário, a causa do incidente e seus impactos.
2. Analisar o incidente utilizando as cinco funções do NIST CSF.
3. Registrar medidas de prevenção, detecção, resposta e recuperação.
4. Identificar melhorias para a segurança da rede e refletir sobre os aprendizados da atividade.

## Arquivos

- [`relatorio-incidente.md`](relatorio-incidente.md): análise do incidente organizada pelas cinco funções do NIST CSF.

## Referências

- [NIST Cybersecurity Framework (CSF)](https://www.nist.gov/cyberframework)
- Google Cybersecurity Certificate — material da atividade sobre análise de incidentes de rede.
