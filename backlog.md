## Backlog e priorização

Esforço calculado pela regra canônica do time (começa em 1 e soma +1 para cada critério):
1. mexe em mais de 3 telas;
2. depende de API, servidor ou outro sistema;
3. mexe em dados (tabela, Edge Function ou RLS);
4. tem incerteza técnica ou alto risco.

Impacto: quanto o item ajuda a reduzir de 30% para 15% os clientes que saem sem pão.

### Fila única, em ordem

| Ordem | Item | Estado | Esforço | Impacto | Prioridade | Por que está aqui |
|---|---|---|---|---|---|---|
| 1 | US03: inscrição simples | Pronto para fazer | 2 | Alto | P1 | Sem inscritos, ninguém recebe aviso |
| 2 | US01: padeiro avisa com um toque | Pronto para fazer | 3 | Alto | P1 | O coração do produto |
| 3 | US02: cliente recebe o SMS | Pronto para fazer | 3 | Alto | P1 | Metade da US01: uma não funciona sem a outra |
| 4 | US04: sair da lista | Pronto para fazer | 2 | Médio | P1 | Obrigatório pela LGPD |
| 5 | Reserva com retirada | Em detalhamento | 4 | Alto | P2 | Resolve o risco "o pão acaba antes de a cliente chegar". Grande: quebrar em partes, começando por uma só padaria |
| 6 | Aviso pelo WhatsApp | Em detalhamento | 4 | Alto | P2 | O canal preferido da persona. Depende da aprovação da Meta. Sobe na fila se a leitura do SMS for baixa |
| 7 | Mostrar quantos pães restam no aviso | Ideia | 2 | Médio | P3 | Barato e ajuda a cliente a decidir se vale sair de casa |
| 8 | Programa de pontos | Ideia | 4 | Médio | P4 | Ninguém pediu ainda: esperar evidência |
| 9 | Pix no app | Ideia | 4 | Baixo | P5 | A cliente pode pagar na retirada e não houve queixa sobre pagamento |

O esforço dos itens 5 a 9 é uma estimativa inicial. Ele deve ser revisto com o time quando o item subir na fila.

### Matriz Impacto × Esforço

|  | Esforço baixo (1-2) | Esforço médio (3) | Esforço alto (4-5) |
|---|---|---|---|
| **Impacto alto** | US03 | US01, US02 | Reserva, WhatsApp |
| **Impacto médio** | US04, Mostrar quantos restam | | Pontos |
| **Impacto baixo** | | | Pix |

### Fora do backlog
- **Entrega em casa:** a cliente mora perto. Fica fora do escopo do produto.

### Decisões que mudaram a priorização
- Decidir o canal tirou a incerteza técnica da US01, e o esforço caiu de 4 para 3. O SMS foi escolhido para o MVP por ser mais rápido de testar; o WhatsApp (esforço 4, por causa da aprovação da Meta) ficou como próximo passo.
- A US04 entra no MVP por obrigação legal (LGPD), mesmo com impacto médio.
