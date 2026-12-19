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

3 Tipos de ataques que acho interessante:
- Ataque usando engenharia social. Pode ser visto como algo que um amador faria por falta de habilidade técnica, mas pelo contrário, uma pessoa com experiência na área sabe as vulnerabilidades mais comuns nas práticas de segurança, e algo que seria desafiador ou impossível de forma remota, se torna fácil através de uma simples conversa. Aqui o foco normalmente é explorar a confidencialidade através de terceiros.
- DoS. Eu não sabia que existia diferenciação entre DDoS e DoS, eu aprendi que DDoS implica uma forma coordenada de DoS, com múltiplas fontes atacando, por exemplo
  uma botnet.
- On-Path Attacks. Conheci há muitos anos atrás o MITM quando ainda era adolescente, o nome sempre achei muito dahora, bem fantasioso. Você estar infiltrado num dispositivo e capturar informações para então enviá-las ou usá-las para o propósito final.
