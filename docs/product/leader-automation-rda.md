# Aurexon — Automação do Líder de Qualidade + Combate ao RDA

## As 5 tarefas que mais comem o tempo do líder
1. Abrir Post-it de defeito repetitivo (mais de 3 casos)
2. Reatividade em grupo corporativo (cobrança, resposta, evidência)
3. SWK — mapa operacional do colaborador (saturação e balanceamento)
4. Análise de defeito (causa, contenção, ação corretiva)
5. Combate ao RDA — riscado, descascado e amassado em carrocerias

## 1. Post-it automático por recorrência
- Cada defeito registrado alimenta um contador por código de defeito,
  modelo, estação e turno.
- Ao passar do limiar (ex.: mais de 3 casos repetitivos na janela definida),
  a Aurexon monta o Post-it pré-preenchido: casos vinculados, fotos,
  veículos afetados, primeira e última ocorrência.
- Líder confirma em um toque; duplicidades viram atualização do mesmo caso.

## 2. Reatividade em grupo corporativo
- Cobrança recebida em canal autorizado vira caso com dono e prazo.
- Resposta padrão assistida: contenção, ação imediata e evidência, geradas
  a partir do caso — líder revisa antes de enviar.
- Sem resposta no prazo: alerta e escalonamento automáticos.
- Resumo de turno gerado sozinho: abertos, fechados, vencendo, recorrentes.

## 3. SWK — mapa operacional do colaborador
O SWK é o mapa operacional do colaborador: mostra as atividades rotineiras
do posto, o tempo de cada uma e a saturação do operador em relação ao takt.
Serve para corrigir saturação excessiva ou avaliar se cabe implementar mais
uma atividade rotineira no posto.
- Mapa digital do posto: atividades, tempos, sequência e deslocamento.
- Saturação calculada automaticamente (tempo ocupado / takt), com alerta
  quando o posto passa do limite seguro.
- Simulador: "se eu adicionar esta atividade, qual fica a saturação?" —
  resposta antes de mudar a linha, não depois do problema.
- Balanceamento assistido: sugestão de mover atividade entre postos
  vizinhos para igualar saturação sem estourar nenhum.
- Histórico de versões do mapa: quem mudou, quando e por quê.

## 4. Análise de defeito assistida
- Linha do tempo do defeito: quando começou, onde, em quais modelos/turnos.
- Ishikawa e 5 Porquês guiados, com sugestões baseadas em casos anteriores
  autorizados.
- Ação corretiva com dono, prazo e verificação de eficácia automática:
  o defeito parou de recorrer?

## 5. Combate ao RDA (riscado, descascado, amassado)
O problema central: ninguém sabe com certeza onde o dano de carroceria nasce,
e cada área atribui à outra. A Aurexon ataca com evidência:
- **Mapa de calor da carroceria** — cada dano registrado na zona exata do
  painel (porta, teto, para-lama, tampa), por modelo e cor.
- **Ponto de nascimento** — cruzamento de zona x estação x turno x horário
  mostra onde o dano aparece primeiro e quem estava no processo.
- **Foto comparativa** — antes/depois por estação em pontos de controle,
  para provar em qual trecho o dano surgiu.
- **Ranking de origem provável** — transporte interno, manuseio, ferramenta,
  dispositivo, peça vizinha; ordenado por evidência, não por opinião.
- **Campanha da semana** — meta diária de RDA, placar por área/turno e
  relatório de fechamento com redução medida.

## Medição da automação
Meta de piloto: automatizar pelo menos 65% do tempo administrativo do líder
nessas 5 tarefas, medido por amostragem de tempo antes/depois e por
indicadores: tempo até abrir Post-it, tempo de resposta no grupo, itens de
SWK auditados, Post-its vencidos e DPU de RDA.
