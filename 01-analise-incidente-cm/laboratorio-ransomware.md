# Laboratório Ransomware — Antivírus x EDR
## Objetivo
Compreender, por meio de uma simulação controlada de ransomware, as diferenças entre a detecção baseada em assinaturas e a detecção comportamental, observando como o antivírus e o EDR atuam na proteção de arquivos.
## Ambiente de teste
A atividade foi realizada em um laboratório educacional isolado, utilizando arquivos fictícios de uma loja de sucos e uma amostra simulada de ransomware (tranca-loja.py).
Foram realizados dois testes, alternando os mecanismos de proteção:
- **Cenário 1:**  EDR ativado e antivírus desativado.
- **Cenário 2:** Antivírus ativado e EDR desativado.


## Cenário 1 — EDR ativado
Com o EDR ativado, a amostra foi executada e começou a realizar alterações em massa nos arquivos da pasta da loja.
O mecanismo identificou o comportamento suspeito, gerou um alerta e encerrou o processo. Entretanto, quatro dos dez arquivos já haviam sido alterados antes da interrupção, enquanto os outros seis permaneceram intactos.
**Resultado observado:** detecção comportamental e interrupção do processo, mas com alterações em parte dos arquivos antes da resposta.
![Laboratório com EDR ativado](ransomware%20-%20EDR.png)

## Cenário 2 — Antivírus ativado
No segundo teste, o antivírus estava ativado e o EDR desativado.
Ao receber a amostra, o antivírus calculou sua impressão digital (SHA-256) e identificou uma correspondência na base de assinaturas, associada à identificação Ransom.TrancaLoja.A.
A execução foi bloqueada antes que a amostra pudesse realizar alterações nos arquivos.
**Resultado observado:** bloqueio preventivo da execução, mantendo os dez arquivos intactos.
![Laboratório com antivírus ativado](ransomware%20-%20antiv%C3%ADrus.png)

## Comparação dos resultados
| Característica | EDR | Antivírus |
|---|---|---| 
| Mecanismo observado | Detecção comportamental | Detecção por assinatura |
|Momento da atuação | Durante a execução |Antes da execução |
|Resultado | Processo interrompido após alterações |Execução bloqueada |
| Arquivos preservados |6 de 10 |10 de 10  |

## O que aprendi
Um dos principais aprendizados foi compreender que prevenção e detecção são mecanismos diferentes e complementares.
O antivírus utilizado no laboratório conseguiu identificar a amostra por meio de uma assinatura conhecida e bloquear sua execução. Já o EDR identificou alterações suspeitas durante a atividade do programa e interrompeu o processo.
Também percebi que a detecção de uma ameaça não significa necessariamente que nenhum dano será causado. No cenário com EDR, quatro arquivos foram alterados antes da interrupção.
Outro ponto importante é que a detecção baseada em assinaturas possui limitações diante de ameaças desconhecidas ou modificadas, enquanto o monitoramento comportamental pode identificar atividades suspeitas mesmo sem conhecer previamente a amostra. Entretanto, isso não garante que toda ameaça será detectada ou bloqueada.
A atividade reforçou a importância de combinar diferentes camadas de proteção, prevenção, monitoramento e resposta a incidentes.
## Considerações finais
O laboratório permitiu observar na prática como diferentes mecanismos de segurança atuam diante de uma ameaça simulada e quais são suas limitações. A experiência contribuiu para fortalecer meu entendimento sobre segurança de endpoints e a importância de soluções complementares de proteção.
