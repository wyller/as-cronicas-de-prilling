# Prilling nível 4 — ficha e estado reconciliados

Ficha original v1.4 recuperada: [Prilling_Ficha_Arcana_Nivel4.html](../fichas/Prilling_Ficha_Arcana_Nivel4.html). Retrato incorporado preservado byte a byte. A ficha é um snapshot nos Arquivos; os recursos atuais são os do estado dinâmico.

- Nível 4, XP 2825/6500, INT16, PV máximo37; atualmente 28/37, CA15 com Armadura Arcana.
- Tocado pelas Fadas: Comando e Passo Nebuloso sempre preparados; 1 conjuração gratuita de cada por descanso longo; saldo atual desconhecido. Registro anterior de Conjurador de Guerra conflitante, não acumular ambos nem alterar combate retroativamente.
- Luzes Dançantes, Área Escorregadia, Nuvem de Adagas; Arrombar transcrita por 100 PO, preparada em lugar de Imagem Espelhada. Preparação restante não recuperada. Negão 9/9 último conhecido; Kito não convocada.
- Espaços atuais 2/4 e 2/3. Nos Arquivos eram 4/4 e 3/3; não restaurar. Iniciativa calculada +5, ordem narrada preservada.

## Estado dinâmico

```json
{
  "nivel": 4,
  "pv": 28,
  "pv_max": 37,
  "ca": 15,
  "inteligencia": 16,
  "destreza": 14,
  "forca": 8,
  "proficiencia": 2,
  "ataque_magico": 5,
  "cd": 13,
  "xp_ultimo_confirmado": 2825,
  "xp_pendente": "E-07 e ratos; não concedido ainda",
  "espacos": {
    "1": 2,
    "2": 2
  },
  "talento": "Tocado pelas Fadas (instrução explícita de salvamento e ficha v1.4; CP002 registrou escolha posterior de Conjurador de Guerra — conflito histórico documentado)",
  "concentracao": "Luzes Dançantes; teste de concentração após danos não registrado, auditar sem retroagir unilateralmente",
  "armadura_arcana": "ativa, duração restante desconhecida",
  "reacao": "Escudo Arcano usado na rodada 1; recuperada no início do turno de Prilling",
  "iniciativa_calculada": 5,
  "iniciativa_combate_preservada": 3,
  "magias_preparadas": null,
  "truques_conhecidos": [
    "Raio de Fogo",
    "Toque Chocante",
    "Mão Mágica",
    "Consertar",
    "Prestidigitação",
    "Luzes Dançantes"
  ],
  "magias_escolhidas_nivel4": [
    "Área Escorregadia",
    "Nuvem de Adagas"
  ],
  "ouro_atual": null,
  "ouro_ultimo_historico": "153 PO 1 PP 2 PC antes da conclusão da primeira incursão",
  "manipulacao_temporal_atual": null,
  "espacos_nivel_1_disponiveis": 2,
  "espacos_nivel_2_disponiveis": 2,
  "talentos": [
    "Resiliente (CON), regra de mesa",
    "Tocado pelas Fadas"
  ],
  "magias_talento_sempre_preparadas": [
    "Comando",
    "Passo Nebuloso"
  ],
  "usos_gratuitos_talento_atual": {
    "Comando": null,
    "Passo Nebuloso": null
  },
  "usos_gratuitos_talento_ultimo_registro_arquivos": {
    "Comando": 1,
    "Passo Nebuloso": 1
  },
  "magias_preparadas_ultimo_registro_parcial": [
    "Arrombar",
    "Passo Nebuloso",
    "Comando (talento)"
  ],
  "arrombar": {
    "estado": "transcrita e preparada no lugar de Imagem Espelhada nos Arquivos; conjurada no baú",
    "custo_po": 100,
    "cd_transcricao_narrada": 12
  },
  "ficha_original_nivel4": "fichas/Prilling_Ficha_Arcana_Nivel4.html",
  "ficha_snapshot": "Arquivos; PV37/37 e espaços completos históricos, não valores atuais",
  "pv_ultimo_registro_arquivos": 37
}
```
