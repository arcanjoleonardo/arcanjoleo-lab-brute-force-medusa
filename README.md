# arcanjoleo-lab-brute-force-medusa

**Aviso legal**: Todos os testes foram executados em laboratório isolado e contido, obedecendo todas as regras legais e éticas de aprendizado em segurança cibernética.

**Arquitetura do Ambiente**: O laboratório de testes de força bruta foi construído com base em duas máquinas virtuais - VMs, Kali Linux e Metasploitable2, em rede Host-Only, atravé do IPs 192.168.56.101 (atacante) e 192.168.56.102 (alvo). Para a execução dos testes, foram feitos os downloads do VirtualBox, em https://www.virtualbox.org/; do Metasploitable2, em https://sourceforge.net/projects/metasploitable/, e, por fim, do Kali Linux, no site https://www.kali.org/

**Cenários Executados (FTP, Web DVWA e SMB)**: Com a utilização da ferramenta medusa e com a informação do ip da máquina-alvo, fizemos o levantamento das portas abertas e vulneráveis. A auditoria identificou que o protocolo ftp permitiria o acesso através de simulação de quebra de senha por força bruta, demonstrando a fragilidade com o acesso autorizado. Em seguida, executamos um ataque de dicionário, utilizado uma wordlist
Em seguida, foi aplicada a mesma técnica no site http://192.168.56.102/dvwa/login.php, demonstrando, outrossim, a fragilidade de senhas fracas que oportunizaram o acesso ao ambiente web.
Na sequência, utilizamos a técnica de Enumeração SMB e Password Spraying.
As mesmas vulnerabilidades (senhas fracas) foram detectadas em todas as atividades deste laboratório, recomendando a utilização de senhas fortes e imprevisíveis.

**Recomendações de Mitigação e Defesa**: Para defender um servidor real contra cada ataque testado (ex: uso de MFA, Rate Limiting, Fail2Ban, desativação de protocolos legados como FTP sem criptografia ou SMB antigo)
