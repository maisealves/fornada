## PRD: Aviso de fornada (MVP)

| Item | Descrição |
|---|---|
| **Problema** | 30% dos clientes do fim da tarde saem sem pão, e a padaria assa no palpite: num dia sobra, no outro falta. |
| **Personas** | **Dona Célia**, 62 anos, mora a duas quadras e compra pão todo dia. **Seu Jorge**, dono e padeiro da padaria, assa as fornadas do fim da tarde no palpite e não pode parar o serviço para responder mensagens. |
| **Objetivo** | Reduzir de 30% para 15% os clientes do fim da tarde que saem sem pão, em 3 meses. |
| **Funcionalidade** | A padaria toca em "saiu do forno" e os clientes inscritos recebem o aviso. |
| **Não funcional** | O aviso chega em até 1 minuto. A cliente se inscreve para receber o aviso em no máximo 2 toques, sem criar senha. |
| **Fora do escopo** | Entrega em casa e pagamento pelo app (Pix). |
| **Riscos** | 1. O padeiro esquecer de tocar no botão na correria. 2. A cliente recebe o aviso, sai de casa e o pão acaba antes de ela chegar, porque no MVP não há reserva. 3. Quem não tem celular fica de fora; por isso, o telefone e a plaquinha na porta continuam valendo. 4. Guardamos o telefone ou o e-mail dos clientes: pela LGPD, é preciso pedir permissão na inscrição, guardar os dados com segurança e deixar a pessoa sair da lista quando quiser. 5. Muita gente ignora SMS por associar a propaganda e golpe: a mensagem precisa trazer o nome da padaria logo no começo. Se a leitura for baixa, a migração para o WhatsApp sobe na fila. |
| **Decisão: canal do aviso** | **SMS no MVP; WhatsApp na versão seguinte.** O SMS chega em qualquer celular, sem instalar nada nem dar permissões, mantém a inscrição em 2 toques e não depende de aprovação de terceiros. Assim testamos a ideia mais rápido. O WhatsApp é o canal preferido da persona e o mais coerente com o benchmark, mas exige a versão empresarial, a verificação da empresa e a aprovação dos modelos de mensagem pela Meta. Se o MVP funcionar, migramos. Descartados: e-mail (a persona quase não abre) e notificação do app (exige instalar e permitir, passa de 2 toques). |
| **Em aberto** | Quantos avisos por dia a cliente aceita receber? |
