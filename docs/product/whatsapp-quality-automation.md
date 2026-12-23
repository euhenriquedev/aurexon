# Aurexon — Automação de Qualidade via Mensagens

## Problema
Defeitos são cobrados em grupos de mensagens, e o líder precisa transformar
essa cobrança em registro formal (Post-it / não conformidade): identificar
veículo, defeito, responsável, prazo e ação. É trabalho manual, repetitivo e
sujeito a duplicidade e esquecimento.

## Fluxo proposto
1. **Captura** — a cobrança chega por canal autorizado (número oficial da
   Aurexon via WhatsApp Business API, app do líder ou integração aprovada).
   Observação: a API oficial do WhatsApp não lê grupos; o desenho correto é o
   líder encaminhar/compartilhar a cobrança para o canal da Aurexon, ou a
   empresa autorizar uma integração oficial.
2. **Interpretação por IA** — extrai veículo/VIN, modelo, defeito, estação,
   foto, quem cobrou e urgência; classifica na taxonomia de defeitos.
3. **Deduplicação** — mesmo veículo + mesmo defeito + janela de tempo =
   mesmo caso; cobranças repetidas viram atualização, não novo registro.
4. **Pré-preenchimento do Post-it** — todos os campos conhecidos já vêm
   preenchidos; campos desconhecidos são pedidos em uma única pergunta.
5. **Confirmação humana** — o líder revisa e confirma em um toque antes de
   abrir no sistema oficial. IA não abre registro sozinha sem validação.
6. **Roteamento e SLA** — responsável, prazo, alertas de vencimento e
   escalonamento automático.
7. **Fechamento assistido** — ação corretiva, evidência fotográfica e
   histórico completo por veículo e por defeito recorrente.

## Meta de automação das atividades do líder
Hipótese a validar em piloto: automatizar pelo menos 65% do tempo gasto em
tarefas administrativas de qualidade — transcrever cobrança, preencher
formulário, cobrar responsável, montar relatório de turno, consolidar
defeitos recorrentes e preparar material de reunião. A medição é por tempo
antes/depois, não por promessa.

## Regras de segurança e conformidade
- Nenhum dado interno de montadora/fornecedor é usado sem autorização formal.
- Exemplos de desenvolvimento são sintéticos ou anonimizados: sem nomes,
  sem VIN real, sem foto interna, sem documento da planta.
- Acesso a sistemas oficiais somente via integração aprovada pela empresa.
- Trilha de auditoria completa: quem confirmou, quando e o que a IA sugeriu.
- LGPD: minimização de dados pessoais, retenção definida e controle de acesso.
