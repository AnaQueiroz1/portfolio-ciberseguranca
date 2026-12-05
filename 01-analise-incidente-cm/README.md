# Análise de um incidente real: o ataque à C&M Software

> Estudo feito no curso "Cibersegurança: princípios, riscos e pensamento de
> segurança", da Alura, a partir de informações públicas sobre o caso.

## Resumo executivo
Em 2025, criminosos aliciaram um funcionário de TI da C&M Software para obter suas credenciais legítimas e realizar transferências financeiras não autorizadas, causando prejuízos de centenas de milhões de reais. O incidente evidenciou falhas nos controles de acesso, autorização e monitoramento, demonstrando que nem todo ataque depende de uma vulnerabilidade técnica. 
Recomendo, como prioridades, a adoção de acesso mínimo com dupla aprovação, monitoramento contínuo de atividades suspeitas e um plano eficiente de resposta e recuperação. A aprovação dos investimentos deve partir da alta direção, considerando o impacto do risco para o negócio.

## Contexto
A C&M Software era responsável por fornecer infraestrutura tecnológica que conectava instituições de pagamento ao Banco Central. Em julho de 2025, a empresa foi envolvida em um incidente de segurança no qual criminosos utilizaram credenciais legítimas de um funcionário para executar transferências financeiras não autorizadas a partir das contas de reserva de instituições financeiras.

O caso chamou atenção por demonstrar como a engenharia social e o comprometimento de pessoas com acesso privilegiado podem representar riscos tão relevantes quanto falhas técnicas em sistemas.
Esta análise tem como objetivo identificar os ativos afetados, compreender as etapas do ataque, avaliar as falhas nos controles de segurança e propor medidas de prevenção, detecção e resposta com base no NIST Cybersecurity Framework (CSF) 2.0.

Para a análise, foram consideradas informações públicas sobre o incidente e referências técnicas do MITRE ATT&CK e do NIST CSF 2.0.

## Linha do tempo
1. **Março de 2025:** um funcionário de TI da C&M foi abordado por criminosos na saída de um bar, em São Paulo. Inicialmente, recebeu R$ 5 mil para mostrar o funcionamento do sistema e, posteriormente, R$ 10 mil para fornecer seu acesso.

2. **Semanas seguintes:** os criminosos passaram a utilizar as credenciais e as orientações fornecidas pelo funcionário para operar no ambiente que conectava instituições de pagamento ao Banco Central.

3. **30 de junho a 1º de julho:** foram realizadas transferências não autorizadas a partir das contas de reserva de pelo menos seis instituições. Somente no caso da BMP, o valor desviado chegou a R$ 541 milhões.

4. **1º e 2 de julho:** o Banco Central determinou o desligamento da C&M do sistema, e parte dos valores foi bloqueada.

5. **A partir de 4 de julho:** o funcionário envolvido foi preso. As investigações também resultaram na prisão de dezenas de outros envolvidos.

## Achados

### Ativos e propriedades afetados
**Os principais ativos afetados foram:**

- **Contas de reserva das instituições de pagamento:** sofreram transferências financeiras não autorizadas.

- **Sistemas de ordens de pagamento:** foram utilizados para executar operações fraudulentas.

- **Credenciais e acessos privilegiados:** o acesso de um funcionário foi comprometido por meio de aliciamento.

- **Confiança no fornecedor:** o incidente afetou a confiança na segurança dos serviços prestados pela C&M.

**Em relação às propriedades de segurança da informação, destacam-se:**

1. Integridade: comprometida pela execução de ordens de pagamento fraudulentas, processadas como se fossem legítimas.

2. Disponibilidade: afetada pelo desligamento da C&M do sistema pelo Banco Central, como medida de contenção.

3. Confidencialidade: não há, nas informações consideradas nesta análise, evidência suficiente para afirmar que houve exposição ou divulgação não autorizada de dados.

### Agente de ameaça e motivação
O agente de ameaça foi um grupo criminoso organizado, com motivação predominantemente financeira.

O principal vetor utilizado foi a engenharia social, direcionada a um funcionário que possuía acesso privilegiado à infraestrutura da empresa. 
Em vez de explorar uma falha diretamente no software, os criminosos manipularam uma pessoa para obter credenciais e orientações que permitissem operar no ambiente.

### Como aconteceu
O ataque pode ser dividido em quatro etapas, relacionadas a técnicas do MITRE ATT&CK:
1. **Aliciamento do funcionário** (T1650, *Acquire Access*): os criminosos compraram o acesso de quem já o tinha.
2. **Entrada com a credencial legítima** (T1078, *Valid Accounts*): entraram sem dificuldade, pois nada parecia anormal.
3. **Operação de ordens de pagamento** (T1657, *Financial Theft*): o grupo executou as transferências dentro do sistema.
4. **Conversão em criptomoedas**, para dificultar o rastreio e a recuperação do dinheiro.



### O que falhou
O principal problema foi a ausência de controles suficientes para impedir que uma única credencial legítima fosse utilizada para executar operações de alto impacto.

Embora o acesso pertencesse a um funcionário autorizado, faltaram camadas independentes de autorização e auditoria. Entre os controles que poderiam ter reduzido o impacto estão:

- Princípio do menor privilégio, limitando o acesso às atividades estritamente necessárias.

- Dupla aprovação para operações financeiras sensíveis.

- Monitoramento de atividades fora do padrão, considerando horários, valores e volumes de operações.

- Auditoria contínua das ações realizadas por usuários privilegiados.

É importante destacar que o incidente não caracteriza, necessariamente, uma vulnerabilidade técnica de software. Não há uma CVE específica a ser corrigida nem uma nota CVSS que represente adequadamente o problema. A fragilidade estava principalmente nos processos, na gestão de identidades e acessos e nos controles de autorização.

Por isso, a análise deve considerar o risco organizacional como um todo, e não apenas a existência de falhas técnicas.

## Recomendações
Com base nas falhas identificadas, proponho três controles, organizados por prioridade:
1. **Acesso mínimo, Zero Trust e dupla aprovação** (função **Proteger**): definir quem pode fazer o quê e exigir uma segunda pessoa para ordens de alto valor. Vem primeiro porque impede o dano, em vez de só detectá-lo.
2. **Monitoramento de comportamento** (função **Detectar**): alertar sobre ações fora do padrão (horário, valor, volume), inclusive com apoio de IA. Vem em segundo porque nenhuma prevenção é perfeita.
3. **Resposta e recuperação** (funções **Responder** e **Recuperar**): auditoria, plano de resposta e bloqueio rápido de valores. Vem em terceiro porque reduz o prejuízo depois que o ataque aconteceu.

**Quem deveria aprovar:** a alta direção, e não só a TI. O risco é crítico para o negócio, e a decisão de investimento é de gestão (função **Governar**). O investimento se compara à perda esperada. O seguro cibernético entra como complemento, nunca como substituto dos controles.


## Decisões e o que deu errado

Inicialmente, tratei o incidente como uma vulnerabilidade técnica que poderia receber uma classificação de gravidade, como o CVSS. Essa hipótese não se confirmou durante a análise, pois não foi identificada uma falha específica de software que pudesse ser corrigida por meio de um patch.

Ao compreender melhor o ocorrido, percebi que o problema estava relacionado principalmente à gestão de acessos, à autorização de operações sensíveis e à ausência de mecanismos independentes de auditoria.

Com isso, mudei a prioridade da minha análise: em vez de concentrar as recomendações em ferramentas ou correções técnicas, passei a priorizar controles de processo, como o princípio do menor privilégio e a dupla aprovação.
Durante a elaboração deste relatório, utilizei inteligência artificial como ferramenta de apoio para organizar as informações coletadas, esclarecer conceitos técnicos e revisar a estrutura da análise. As informações apresentadas foram confrontadas com fontes públicas e referências técnicas, e as recomendações e conclusões foram avaliadas criticamente, considerando o contexto do incidente. A ferramenta foi utilizada como apoio ao processo de aprendizagem, sem substituir a pesquisa, a interpretação e as decisões tomadas ao longo do trabalho.


## Minha extensão
Além das atividades propostas no curso, realizei exercícios complementares para aprofundar meu entendimento sobre segurança defensiva e análise de ameaças.
1. **Laboratório de Ransomware: antivírus e EDR**
Participei de atividades práticas em um ambiente controlado de laboratório, utilizando simulações relacionadas a ransomware para compreender como ferramentas de segurança atuam na identificação e no monitoramento de ameaças. Durante os exercícios, explorei conceitos de antivírus e EDR (Endpoint Detection and Response), observando suas funcionalidades e a importância da detecção e resposta a comportamentos maliciosos.
> Laboratório de Ransomware — Antivírus x EDR
> Atividade prática em ambiente controlado para compreender
> e comparar mecanismos de prevenção e detecção de ameaças.
[Ver documentação do laboratório](laboratorio-ransomware.md)

2. **Análise de um cenário fictício com MITRE ATT&CK Navigator**
Como exercício complementar, utilizei inteligência artificial para elaborar um cenário fictício de incidente cibernético, com o objetivo de praticar a identificação e o mapeamento de técnicas no MITRE ATT&CK Navigator.
A partir do cenário, realizei o exercício de relacionar as etapas do ataque às técnicas correspondentes na matriz, consultando a documentação do MITRE ATT&CK para conferir os mapeamentos.
Essa atividade permitiu reforçar meu entendimento sobre o funcionamento do framework e desenvolver maior familiaridade com a análise e a classificação de comportamentos de ameaças.

>Análise de Cenário Fictício — Rede de Clínicas Vida Plena
>Simulação de um incidente cibernético para praticar a identificação de etapas de um ataque e o mapeamento de técnicas e táticas com o MITRE ATT&CK.
[Ver documentação da análise](analise-caso-ficticio.md)

**Aprendizados**
As atividades complementares ajudaram a aproximar os conceitos estudados da aplicação prática. O laboratório permitiu compreender melhor os mecanismos de detecção e monitoramento, enquanto o exercício com o ATT&CK Navigator fortaleceu minha capacidade de interpretar cenários de ataque e relacioná-los a técnicas conhecidas.


## Referências

**Reportagens e análises sobre o caso**
- CNN Brasil: [Entenda o ataque hacker em prestadora de serviços financeiros](https://www.cnnbrasil.com.br/nacional/centro-oeste/df/entenda-ataque-hacker-milionario-em-prestadora-de-servicos-financeiros/)
- CNN Brasil: [Ataque hacker desviou R$ 541 milhões "em massa", diz polícia](https://www.cnnbrasil.com.br/nacional/sudeste/sp/ataque-hacker-desviou-r-541-milhoes-em-massa-diz-policia/)
- Olhar Digital: [Ataque hacker atinge empresa ligada ao sistema bancário brasileiro](https://olhardigital.com.br/2025/07/02/seguranca/ataque-hacker-atinge-empresa-ligada-ao-sistema-bancario-brasileiro/)
- WeLiveSecurity (ESET): [O que aprendemos com o caso da C&M Software](https://www.welivesecurity.com/pt/cibercrime/o-que-aprendemos-com-o-caso-da-cm-software/)
- LACNIC: [Ataque bilionário ao sistema financeiro (PDF)](https://blog.lacnic.net/wp-content/uploads/2025/08/ataque-bilionaario-ao-sistema-financeiro.pdf)

**Frameworks**
- MITRE ATT&CK: [T1650 Acquire Access](https://attack.mitre.org/techniques/T1650/), [T1078 Valid Accounts](https://attack.mitre.org/techniques/T1078/), [T1657 Financial Theft](https://attack.mitre.org/techniques/T1657/)
- NIST: [Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/cyberframework)


