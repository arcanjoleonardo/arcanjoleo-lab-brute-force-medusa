# arcanjoleo-lab-brute-force-medusa

**Aviso legal**: Todos os testes foram executados em laboratório isolado e contido, obedecendo todas as regras legais e éticas de aprendizado em segurança cibernética.

**Arquitetura do Ambiente**: O laboratório de testes de força bruta foi construído com base em duas máquinas virtuais - VMs, Kali Linux e Metasploitable2, em rede Host-Only, através dos IPs 192.168.56.101, atacante, ![IP do Kali Linux](images/ipkalilinux.png) e 192.168.56.102, alvo. ![IP do Metasploitable 2](images/ipmetasploitable2.png) Para a execução dos testes, foram feitos os downloads do VirtualBox, em <https://www.virtualbox.org/>; do Metasploitable2, em <https://sourceforge.net/projects/metasploitable/>, e, por fim, do Kali Linux, em <https://www.kali.org/>.

**Cenários Executados (FTP, Web DVWA e SMB)**: Com a utilização da ferramenta medusa e com a informação do ip da máquina-alvo, ![Teste de Ping](images/ping-c3ip.png) fizemos o levantamento das portas abertas e vulneráveis. A auditoria buscou identificar se o protocolo FTP antigo apresentaria falhas de segurança. A enumeração confirmou que as portas 21, 22, 80, 139 e 445 estavam abertas. ![Enumeração de Portas com Nmap](<images/nmap-sV-penumeraçãoportas.png>)
Confirmada a conexão e exigidos login e senha, elaboramos listas (wordlists) de usuários e senhas possíveis ![Criação das Wordlists](images/criandowordlists.png) e executamos o ataque de força bruta com o Medusa para simular a quebra de senha por força bruta, ![Ataque Brute Force com Medusa](images/forcebrute-successful.png) demonstrando a fragilidade por meio do acesso obtido. ![Acesso autorizado no FTP](images/acessoautorizadoftp.png)

Em seguida, foi aplicada a mesma técnica no site http://192.168.56.102/dvwa/login.php, demonstrando, outrossim, a fragilidade de senhas fracas que oportunizaram o acesso ao ambiente web.
Na sequência, utilizamos a técnica de Enumeração SMB e Password Spraying.
As mesmas vulnerabilidades (senhas fracas) foram detectadas em todas as atividades deste laboratório, recomendando a utilização de senhas fortes e imprevisíveis.

**Recomendações de Mitigação e Defesa**: Para defender um servidor real contra cada ataque testado faz-se necessário: a utilização de senhas fortes e diferentes para aplicações distintas, uso de MFA, configuração de Rate Limiting, Fail2Ban, desativação de protocolos legados como FTP sem criptografia ou SMB antigo.

## Principais comandos utilizados no laboratório:

Enumeração de portas e serviços
'''bash
nmap -sV -p 21,22,80,139,445 192.168.56.102

Força bruta no serviço FTP com Medusa
'''bash
medusa -h 192.168.56.102 -U users.txt -P pass1.txt -M ftp -t 6
