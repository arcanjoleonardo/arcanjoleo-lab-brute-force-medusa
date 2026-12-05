# arcanjoleo-lab-brute-force-medusa
Laboratório de auditoria de força bruta e medidas de mitigação com Kali Linux, Medusa e Metasploitable 2
Para execução deste laboratório baixamos o VirtualBox, no site https://www.virtualbox.org/; o Metasploitable2, no site https://sourceforge.net/projects/metasploitable/, e o Kali Linux, no site https://www.kali.org/
Através do aplicativo VirtualBox, foi possível criar duas máquinas virtuais, a atacante, com o Kali Linux e suas ferramentas, e a atacada, com a Metasploitable2, devidamente configurados em rede interna (host-only).
Com a utilização da ferramenta medusa e com a informação do ip da máquina-alvo, fizemos o levantamento das portas abertas e possivelmente vulneráveis. A auditoria identificou que o protocolo ftp permitiria o acesso através de simulação de quebra de senha por força bruta, demonstrando a fragilidade com o acesso autorizado.
Em seguida, foi aplicada a mesma técnica no site http://192.168.56.102/dvwa/login.php, demonstrando, outrossim, a fragilidade de senhas fracas que oportunizaram o acesso ao ambiente web.
Na sequência, utilizamos a técnica de Enumeração SMB e Password Spraying.
As mesmas vulnerabilidades (senhas fracas) foram detectadas em todas as atividades deste laboratório, recomendando a utilização de senhas fortes e imprevisíveis.
