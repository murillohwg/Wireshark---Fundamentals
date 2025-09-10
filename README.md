#Guia Prático de Wireshark para Análise de Segurança


Introdução: O que é o Wireshark e por que ele é Essencial?
O Wireshark é o analisador de protocolos de rede mais utilizado no mundo. De forma simples, ele é um "microscópio" que nos permite capturar e visualizar o tráfego que passa por uma rede em tempo real. Cada pacote de dados, que normalmente é invisível, pode ser inspecionado em detalhes.

Para um profissional de cibersegurança, o Wireshark não é apenas uma ferramenta, é um instrumento fundamental. A capacidade de "ver" o tráfego na sua forma mais crua é o que nos permite:

Detectar ameaças que outras ferramentas podem não ver.

Investigar incidentes de segurança para entender a causa raiz.

Analisar o comportamento de malwares na rede.

Solucionar problemas complexos de conectividade.

Este repositório serve como um guia de referência sobre os conceitos e comandos essenciais do Wireshark aplicados a cenários de segurança da informação.

#Casos de Uso em Cibersegurança
A proficiência em Wireshark é crucial em diversas áreas da segurança digital. Abaixo estão alguns dos principais casos de uso:


1. Análise de Infecções por Malware
Quando um malware infecta uma máquina, ele quase sempre se comunica pela rede para baixar novos componentes ou para contatar seu servidor de Comando e Controle (C2). Com o Wireshark, um analista pode:

Identificar o download inicial do malware (geralmente via HTTP ou SMB).

Descobrir os domínios e IPs maliciosos com os quais o malware se comunica através de consultas DNS.

Reconhecer padrões de comunicação de C2, como "beacons" (conexões periódicas para o mesmo servidor).

2. Detecção de Atividades Suspeitas na Rede
Muitas fases de um ataque cibernético deixam rastros na rede. O Wireshark permite identificar:

Varreduras de Rede (Scans): Detectar quando um atacante está mapeando a rede, procurando por portas abertas e serviços vulneráveis (ex: scans TCP SYN).

Tentativas de Força Bruta: Visualizar múltiplas tentativas de login falhas para serviços como SSH, FTP ou RDP.

Movimentação Lateral: Observar um host tentando se comunicar com outras máquinas na rede interna usando protocolos como SMB ou WinRM, um sinal de que um atacante está tentando expandir seu acesso.

3. Análise Forense e Resposta a Incidentes (DFIR)
Após um incidente de segurança, o Wireshark é usado para reconstruir a sequência de eventos. Capturas de pacotes (.pcap) servem como uma evidência digital imutável, permitindo:

Determinar o ponto de entrada exato de um ataque.

Identificar se dados sensíveis foram exfiltrados da rede.

Extrair arquivos e outros artefatos da captura de tráfego para análise posterior.


#Filtros Essenciais para Análise de Segurança
A habilidade mais importante no Wireshark é o domínio dos filtros de visualização, que isolam o tráfego relevante em meio a milhões de pacotes.

#Filtragem por IP:

Ver todo o tráfego de/para um IP específico: ip.addr == 192.168.1.10

Ver o tráfego originado de um IP: ip.src == 192.168.1.10

Ver o tráfego destinado a um IP: ip.dst == 192.168.1.10

#Filtragem por Protocolo:

Mostrar apenas tráfego web não criptografado: http

Mostrar apenas consultas e respostas DNS: dns

Mostrar tráfego de compartilhamento de arquivos Windows: smb

#Filtragem por Porta:

Mostrar tráfego TCP na porta 443 (HTTPS): tcp.port == 443

Mostrar tráfego UDP na porta 53 (DNS): udp.port == 53

Combinação de Filtros (Lógica AND / OR):

Tráfego web do IP 192.168.1.10: ip.addr == 192.168.1.10 and http

Tráfego DNS ou HTTP: dns or http

#Filtros Avançados:

Encontrar downloads de arquivos executáveis via HTTP: http.request.method == "GET" and http.request.uri contains ".exe"

Encontrar consultas DNS para um domínio específico: dns.qry.name contains "exemplo.com"



#Conclusão
Dominar o Wireshark é uma jornada contínua, mas fundamental para quem deseja se aprofundar na área de segurança de redes. A visibilidade que ele proporciona é a base para a detecção e resposta a ameaças. Este guia resume os conceitos e comandos que formam o alicerce para qualquer análise de segurança eficaz.
