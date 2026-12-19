# estudos-ciberseguranca
Data: 16/12/2026

Objetivo de hoje: 
- Aprender o básico do básico do Git.

O que aprendi:
- Aprendi que dá pra criar um branch e mudar pra ele numa linha só com git switch -c (nome_do_branch)
- Que rebase é uma forma mais "clean" do git merge, pois o histórico não bifurca, porém recria os commits no outro branch
- Comandos básicos como git switch e commit

Data: 17/12/2026

Objetivo de hoje:
- Aprender o básico do básico de cybersecurity no Cisco

Qual foi o foco:
- Aprender o que é a tríade CIA, ou cube, que é como estava escrito no Cisco.
- CIA: Confidencialidade, Integridade e Disponibilidade (Availability)
  São três princípios seguidos com o objetivo de proteger a informação. Falarei resumidamente o que entendi sobre para não virar textão:
  - A confidencialidade é o ato de restringir o acesso à informação de pessoas não autorizadas. Ex: login e senha, 2FA.
  - Integridade é criar formas para evitar mudanças acidentais ou intencionais em partes importantes do sistema/em informações importantes. Ex: Hash function.
  - Disponibilidade é garantir que o que pessoa autorizada precisar naquele momento sempre estará disponível para ela. Ex: Mantendo hardware em bom estado.

Data: 18/12/2026

Objetivo de hoje:
- Aprender o básico sobre ataques cibernéticos, incluindo tipos de ataques e o que cada um faz.
- Instalar o git no pc e fazer o commit pelo PowerShell, editando o README pelo Notepad++

3 Tipos de ataques que acho interessante:
- Ataque usando engenharia social. Pode ser visto como algo que um amador faria por falta de habilidade técnica, mas pelo contrário, uma pessoa com experiência na área sabe as vulnerabilidades mais comuns nas práticas de segurança, e algo que seria desafiador ou impossível de forma remota, se torna fácil através de uma simples conversa. Aqui o foco normalmente é explorar a confiança e atingir a confidencialidade através de terceiros. A forma de se defender é principalmente tendo boas práticas de segurança e um treinamento adequado para os funcionários.
- DoS. Eu não sabia que existia diferenciação entre DDoS e DoS, eu aprendi que DDoS implica uma forma coordenada de DoS, com múltiplas fontes atacando, por exemplo
  uma botnet. Atinge o principio da disponibilidade, fazendo com que um ou mais serviços não fiquem disponíveis para quem precisa usá-los. Uma forma de se defender é tendo formas de atrasar ou impedir uma máquina de fazer múltiplas requests em um curto período de tempo.
- On-Path Attacks. Conheci há muitos anos atrás o MITM quando ainda era adolescente, o nome sempre achei muito dahora, bem fantasioso. Você estar infiltrado num dispositivo, uma rede, entre outros, e capturar informações para então enviá-las ou usá-las para o propósito final. Atinge o principio da confidencialidade, uma pessoa indevida com acesso indevido. Existem diversas formas de se defender, mas também existem diversas formas de realizar esse ataque. Então de tudo um pouco é necessário para evitá-lo, é necessário boas práticas de segurança em todos sentidos.

LINHA SENDO ALTERADA COMO TESTE

Data: 19/12/2026

Objetivo de hoje:
- Aprender o básico sobre defesas à ataques computacionais.

3 tipos de defesas que achei interessante e 1 tipo de ataque que cada uma evita:
- 2FA. Evita que ataques como bruteforce de senha funcionem sozinhos pois além da senha o atacante precisaria do segundo fator, como um fingerprint, código por SMS, etc. Uso muito pois atualmente é quase impossível seus dados não vazarem uma hora ou outra.
- OAuth. Muito prático e seguro, desde que a conta que vc esteja usando para o OAuth esteja segura. Evita um MITM, pois não tem informação sensível para captura num login usando OAuth.
- InPrivate. Usar a guia anônima e evitar que sites criem cookies, salves suas senhas, etc. Isso evita pessoas que tem acesso ao mesmo dispositivo que você facilmente coletem suas informações, evitando um possível ataque por Engenharia Social.