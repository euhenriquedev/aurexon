# Aurexon Quality AI — Blueprint de Produto

## Tese
A Aurexon deixa de ser uma agência genérica de "automação e IA" e passa a ser
uma empresa de produto: **IA de suporte à qualidade veicular** para montadoras
e, principalmente, para a cadeia de fornecedores automotivos.

Cliente-âncora de referência: o ecossistema do Polo Automotivo Stellantis de
Goiana (PE) — planta com capacidade de 280 mil veículos/ano, que produz Jeep
Renegade, Compass e Commander, Fiat Toro e Ram Rampage, com parque de
fornecedores no mesmo perímetro industrial.

## Problema
Qualidade em linha de montagem ainda depende de inspeção visual humana,
checklists em papel/planilha, registros dispersos e reação tardia ao defeito.
Resultado: retrabalho caro, escapes para o cliente, auditorias lentas e pouca
rastreabilidade entre defeito, causa raiz e ação corretiva.

## Produto (módulos)
1. **Inspeção visual assistida** — câmera + modelo de visão detecta defeitos
   de superfície, montagem, etiqueta, torque visual e presença/ausência de
   componentes; humano confirma (human-in-the-loop).
2. **Taxonomia de defeitos + registro guiado** — app do inspetor com foto,
   VIN, estação, turno e classificação padronizada em segundos.
3. **Rastreabilidade por VIN** — histórico completo do veículo: defeitos,
   retrabalho, liberações e responsáveis.
4. **SPC e analytics de qualidade** — DPU, FTT, Pareto de defeitos, cartas de
   controle e alertas de deriva de processo em tempo real.
5. **Copiloto de qualidade (IA)** — busca em normas, instruções de trabalho e
   histórico de não conformidades autorizados; sugere causa raiz e ação
   corretiva com base em casos anteriores (8D assistido).
6. **Qualidade de fornecedores** — portal de não conformidades, planos de
   ação e evidências entre montadora, sistemistas e fornecedores.

## KPIs que o produto move
- FTT (First Time Through) e DPU (defeitos por unidade)
- Horas de retrabalho por veículo
- Taxa de escape (defeito que sai da planta)
- Tempo de auditoria e de fechamento de não conformidade
- Custo de má qualidade (scrap + retrabalho + garantia)

## Estratégia de entrada (realista)
Vender direto para uma montadora global exige homologação longa (IATF 16949,
segurança da informação, procurement). A entrada é pela borda:
1. **Fornecedores e prestadores de inspeção/retrabalho** do polo industrial —
   dor imediata, decisão rápida, piloto pago pequeno.
2. Piloto de 60-90 dias em uma estação/processo, com KPI antes/depois.
3. Case documentado -> expansão para outros fornecedores -> credencial para
   conversar com a montadora.

## MVP (primeira versão vendável)
- App de registro de defeitos com foto + VIN + taxonomia (iOS/Android/web)
- Painel web: Pareto, DPU/FTT, lista de não conformidades e ações
- Detecção visual de 3-5 defeitos frequentes com confirmação humana
- Exportação de relatório de auditoria em PDF

## Arquitetura
- Captura: app nativo (Swift) + câmeras industriais/USB
- Visão computacional: modelo treinado por defeito, inferência na borda
- Backend: API + banco relacional, trilha de auditoria completa
- IA generativa: apenas sobre documentos autorizados do cliente, com fontes
- Segurança: LGPD, controle de acesso por papel, logs, dados do cliente
  nunca usados para treinar modelos de terceiros

## Modelo comercial (hipótese a validar)
- Piloto pago: escopo fechado, 60-90 dias, KPI combinado antes
- SaaS por planta/estação + implantação
- Expansão por módulo (visão, fornecedores, copiloto)

## Riscos e limites honestos
- Sem acesso a dados reais de linha, o modelo de visão nasce fraco: o piloto
  precisa coletar imagens rotuladas com o cliente.
- IA não substitui o inspetor nem a responsabilidade da qualidade: ela
  assiste, registra e alerta. Decisão final é humana.
- Nenhum dado interno de montadora deve ser usado sem autorização formal.
