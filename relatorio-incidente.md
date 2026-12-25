Resumo
A organização sofreu um ataque DoS que deixou a rede interna sem responder por duas horas. Um agente mal-intencionado fez um flood de pings ICMP, aproveitando um firewall não configurado. A equipe respondeu bloqueando a entrada de pacotes ICMP, colocando offline os serviços de rede não críticos e restaurando os críticos.

Identificar
O ataque foi um DoS do tipo ICMP flood (enxurrada de pings), provavelmente de uma única origem, embora o cenário não informe. Foram afetados o tráfego e os serviços da rede interna, o que atrapalhou o trabalho da empresa por cerca de duas horas. A falha estava no firewall, que não estava configurado. Auditorias de segurança regulares, varreduras de vulnerabilidades, testes de invasão e testes do firewall em ambiente isolado ajudam a achar esse tipo de falha antes do ataque.

Proteger
A equipe já implementou uma regra de firewall para limitar a taxa de pacotes ICMP, a verificação do IP de origem (contra IP spoofing) e um IDS/IPS. Como melhorias, a empresa deve manter os sistemas com os patches de segurança mais recentes, revisar periodicamente a configuração do firewall, segmentar a rede para que um ataque não pare tudo e, se usar nuvem, avaliar um serviço anti-DDoS do provedor.

Detectar
Usar um SIEM com alertas automáticos para picos de tráfego ICMP, cruzando os tráfegos e comparando com o padrão normal de cada horário. Manter o monitoramento contínuo da rede e o IDS/IPS, revisar os logs do firewall em busca de ICMP de IPs não confiáveis e usar um packet sniffer, como o tcpdump, para capturar e analisar o tráfego quando houver suspeita.

Responder
Seguir um playbook conhecido por toda a equipe. Em um novo ataque: conter bloqueando a entrada de ICMP, isolando a rede afetada (com segmentação, só a parte com problema) e tirando do ar os serviços não críticos. Neutralizar corrigindo as regras do firewall e bloqueando a origem. Analisar com os logs, as capturas do tcpdump e os alertas do SIEM. Comunicar a equipe e melhorar o playbook depois.

Recuperar
Restaurar primeiro os serviços de rede críticos e depois os não críticos. Verificar se a rede voltou ao normal e monitorar. Avisar a equipe e os usuários internos de que os serviços voltaram. Melhorar o processo: corrigir a configuração do firewall e deixar a rede mais resistente a novos floods.

Reflexões/Notas
(espaço para você: o que aprendeu com esta atividade)
