# Análise de Incidente Cibernético — Rede de Clínicas Vida Plena 

## 1. Objetivo
Este exercício teve como objetivo praticar a identificação e classificação de técnicas utilizadas em um ataque cibernético, utilizando o framework MITRE ATT&CK.
O cenário foi criado com auxílio de Inteligência Artificial para fins exclusivamente educacionais, permitindo praticar a análise de diferentes etapas de um ataque, desde o acesso inicial até o impacto causado pelos criminosos. 

## 2. Cenário analisado
A Rede de Clínicas Vida Plena, organização fictícia, foi utilizada como cenário de um ataque cibernético simulado.
A atividade começou quando uma funcionária do setor financeiro recebeu um e-mail com um documento Word que aparentava ser uma fatura. Após abrir o arquivo e habilitar as macros, um script malicioso foi executado e baixou um programa para o computador.
O programa estabeleceu comunicação periódica com um servidor externo dos atacantes por HTTPS. Para manter a execução após reinicializações, foi criada uma tarefa agendada.
Posteriormente, os atacantes obtiveram credenciais de administrador do domínio por meio da leitura da memória do processo LSASS. Com essas credenciais, acessaram outros servidores utilizando Remote Desktop.
No servidor de arquivos, coletaram prontuários e planilhas, compactaram os dados com 7-Zip e enviaram aproximadamente 40 GB para um serviço de armazenamento em nuvem por meio do Rclone.
Por fim, executaram ransomware para criptografar os servidores. Antes da criptografia, removeram as cópias de sombra do Windows com o comando vssadmin. Os criminosos exigiram pagamento em criptomoeda e ameaçaram divulgar os dados roubados.

## 3. Mapeamento MITRE ATT&CK
As técnicas identificadas foram organizadas e visualizadas no MITRE ATT&CK Navigator, permitindo representar os comportamentos do ataque dentro das diferentes táticas do framework.

![Mapeamento das técnicas no MITRE ATT&CK Navigator](Rede_de_Clnicas_Vida_Plena_fictcio_fevereiro_de_2026%20(2).svg)

## 4. Impactos identificados
A análise do cenário permite identificar impactos nos três pilares da segurança da informação:
- **Confidencialidade:** comprometida pela coleta e transferência não autorizada de prontuários e planilhas para armazenamento externo.
- **Integridade:** afetada pela criptografia dos arquivos e servidores.
- **Disponibilidade:** comprometida pela interrupção do acesso aos sistemas e pela dificuldade de recuperação dos dados.
Além dos impactos técnicos, o cenário apresenta riscos operacionais, financeiros e reputacionais, especialmente pela natureza sensível das informações armazenadas pela organização.

## 5. Oportunidades de melhoria
A partir da análise, foram identificadas medidas que poderiam reduzir a probabilidade de ocorrência ou os impactos de ataques semelhantes.
Em relação à segurança de e-mail, seria importante implementar mecanismos de filtragem de mensagens maliciosas, restringir a execução de macros provenientes de arquivos não confiáveis e promover treinamentos de conscientização para os funcionários.
No controle de execução, recomenda-se restringir a utilização de scripts e aplicações não autorizadas, por meio de políticas de controle de aplicações. Também seria importante fortalecer a proteção de credenciais, aplicando mecanismos de proteção ao LSASS e monitorando atividades suspeitas relacionadas à extração de informações de autenticação.
Quanto ao controle de acesso, a organização poderia adotar o princípio do menor privilégio, restringindo o uso de contas administrativas apenas a quem realmente necessita dessas permissões. O monitoramento contínuo também seria fundamental para identificar comportamentos incomuns, como criação de tarefas agendadas suspeitas, conexões externas periódicas e movimentação lateral entre servidores.
Para proteger os dados institucionais, seria necessário monitorar transferências atípicas de arquivos e estabelecer controles para o envio de informações a serviços externos de armazenamento. Por fim, a organização deveria manter cópias de segurança isoladas e protegidas contra alterações ou exclusões realizadas por contas comprometidas, além de testar periodicamente os procedimentos de restauração.

## 6. Aprendizados
O exercício permitiu compreender como diferentes comportamentos podem estar relacionados ao longo de uma cadeia de ataque.
Um dos principais aprendizados foi diferenciar ações que podem parecer semelhantes, mas representam técnicas distintas. Por exemplo, a abertura de um arquivo malicioso, a execução de um script e a utilização de credenciais válidas são comportamentos diferentes e devem ser analisados separadamente.
Também foi possível praticar a identificação de técnicas específicas, em vez de selecionar apenas categorias gerais no MITRE ATT&CK.
A atividade reforçou a importância de compreender o contexto de cada ação antes de realizar o mapeamento, evitando classificações baseadas apenas em palavras-chave ou ferramentas mencionadas no cenário.

## 7. Metodologia e uso de Inteligência Artificial
O cenário fictício foi elaborado com auxílio de Inteligência Artificial, com o objetivo de criar uma situação prática para treinamento.
A identificação das técnicas, o estudo do framework e a construção do mapeamento no MITRE ATT&CK Navigator fizeram parte do exercício de aprendizagem, utilizando o material do curso como referência para conferência das classificações.
Nota: este exercício possui finalidade exclusivamente educacional. A Rede de Clínicas Vida Plena e os acontecimentos descritos são fictícios e não representam um incidente real.

