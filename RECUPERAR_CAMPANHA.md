# RECUPERAR A CAMPANHA EM QUALQUER CONVERSA FUTURA
## Prompt de restauração (copie)
> Sou o jogador de **As Crônicas de Prilling**. O arquivo canônico está em `https://github.com/wyller/as-cronicas-de-prilling`. Antes de narrar ou fazer rolagens, consulte RECUPERAR_CAMPANHA.md, INSTRUCOES_MESTRE.md, regras.md, estado/atual.json, o checkpoint mais recente, historico/eventos.jsonl, PENDENCIAS.md e as fichas apropriadas. Reconstrua a situação atual, liste conflitos e pendências sem inventar respostas. O jogador controla exclusivamente Prilling e seus familiares; o mestre controla os demais. **Não comece uma cena até eu confirmar.**
## Procedimento
1. Acesse o repositório na branch `main`, confira commit de referência e últimos commits.
2. Leia `manifesto.json` e `INSTRUCOES_MESTRE.md`; identifique versão das fichas e regras.
3. Leia `estado/atual.json` e último checkpoint em `checkpoints/`; confira todos os eventos posteriores em `historico/eventos.jsonl`.
4. Consulte `consulta/` e, ao precisar de certeza, as fichas HTML originais em `fichas/`.
5. Reconstitua data/hora ficcional, posição, PV, condições, espaços de magia, XP, moedas, suprimentos, integrantes presentes, missões, relações e cenas em aberto.
6. Se arquivos divergirem, **não improvise**: prevalecem decisões posteriores explicitamente aprovadas, depois regras aprovadas, eventos posteriores confirmados, fichas versionadas, memória auxiliar. Marque ambiguidades.
7. Não transforme nenhuma nota de preparação em acontecimento já jogado. O CP000_PREPARATORIO **não significa** que a aventura começou.
8. Continue da última ação confirmada, preservando a liberdade de Prilling, sem proteção de roteiro.
9. Depois de cada sessão, grave eventos incrementais, atualize estado e adicione novo checkpoint imutável; faça commit e ofereça resumo e SHA ao jogador.
## Limites
- O GitHub arquiva dados, mas uma conversa nova exige acesso ao repositório (conector, navegação ou cópia dos arquivos).
- Não existe indexação vetorial automática (RAG) configurada. `consulta/` serve à recuperação textual.
- Uma alteração no repositório só está salva quando o commit for confirmado e seu SHA registrado.
- Não há segredo narrativo persistente fora do que foi explicitamente armazenado. Em repositório público, manter apenas informações apropriadas ao jogador.
## Condição especial
A campanha acompanha **a vida de Prilling**, mas ele **não tem vantagem mecânica**. Morte definitiva encerra a história e recebe epílogo, não um personagem substituto.

## Atualização oficial
Consultar `manifesto.json` para localizar o checkpoint vigente. CP003 vigente: revisão documental de CP002, Setor de Descarte, rodada 2, turno do guarda 1. O checkpoint dos Arquivos foi recuperado como histórico, anterior ao retorno ao laboratório; não usar para regressão. Nunca reiniciar no cais ou em sessão anterior. CP000 e CP000_PREPARATORIO são registros históricos.

Antes de narrar, apresentar PV28/37, CA15, espaços 2/4 e 2/3, um rato vivo, dois guardas e Negão atrás. Confirmar com jogador. Não executar ações na pausa.

Ficha original nível 4 recuperada: `fichas/Prilling_Ficha_Arcana_Nivel4.html` (snapshot nos Arquivos, PV37/37). Para recursos de combate prevalece `estado/atual.json` (PV28/37). Tocado pelas Fadas consta da ficha e da instrução explícita de salvamento; não acumular Conjurador de Guerra, nem refazer resultados do combate. Ver pendências e E0006.

## Atualização vigente — 11/12/2026 (CP005)
CP005 substitui todas as indicações anteriores de pausa. Prilling está nos Arquivos dos Investigadores após resgate na torre, paciente entregue a Mirabel e contratos pagos (140 PO; saque 42 PO). Negão acompanhou o primeiro marinheiro; reencontro não confirmado. Consultar `estado/atual.json`, `checkpoints/CP005_2026-12-11.json` e E0008 em `historico/eventos.jsonl` antes de narrar. Saldo total, XP, PV atuais, espaços e horário final pendentes de reconciliação; não usar valores históricos como atuais. Nenhuma ação adicional executada.
